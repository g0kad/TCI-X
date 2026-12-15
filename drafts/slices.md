# TCI-X draft: several slices in one radio

*Draft, not part of TCI-X 1.0. First written 5 Nov 2026, from [#4](https://github.com/g0kad/TCI-X/issues/4). Comments are welcome before this goes into a minor version.*

## 1. Why

**One radio, one transmitter, several receivers.** An SDR can run several receivers at once in the same hardware: a FLEX-6400 has two slices, a FLEX-6600 four, a Hermes Lite 2 or ANAN can cut up to eight receivers from its hardware, and a direct-sampling receiver, whose ADC hears all of HF at once, has as many as its computer has time to tune. Each can be tuned anywhere the radio receives, with its own mode and audio, and any one of them can be the one the transmitter uses. This draft is about those **slices**.

It isn't about several radios. A server that serves several radios gives each its own connection (its own port, its own `trx 0`), as the reference server does; nothing here changes that.

**Slices are not separate radios.** A server shouldn't present one radio's slices as several radios, each on its own connection with its own `trx 0`: they share one transmitter, one power amplifier and one set of transmit settings, which separate radios don't. Shown as separate radios, each appears to have a transmitter of its own, so TX ownership (B14) no longer covers them and two clients could key the same transmitter from two "radios"; a change to a setting they share (`pa_enable`, `predistortion`, `band_filter`, and usually `drive`) changes all the others without their clients being told; and a client can't show the slices together. A server that wants a connection per slice for programs that know only `trx 0` uses slice ports (§5), which are the same radio.

Base TCI numbers these slices as transceivers (`trx`), as ExpertSDR does, and some base TCI clients choose one by its index. The TCI fork of fldigi lets the user pick a "receiver slice" from 1 to 8 (trx 0 to 7), and WSJT-X offers "TCI Client RX1" and "RX2" (trx 0 and 1). On ExpertSDR each index is a slice with its own frequency, mode and audio, and keying it transmits from it. A server for an SDR with several slices can offer the same, so that these clients work unchanged.

## 2. On the wire

- **Base clients too.** A server whose radio has N slices says `trx_count:N` to every client, base or TCI-X, and they take indices 0 to N−1.
- **N is fixed at start.** A server chooses N when it starts and doesn't change it while clients are connected: base clients read `trx_count` once. (A FlexRadio's slices are also limited by its licence and taken by other clients such as SmartSDR, so its server chooses N with that in mind.) The Hermes Lite 2 server uses N = 8, and a later HL2 firmware may allow 12. KADRAD's hub on an RX888 MkII uses N = 4 unless it's told another number, up to 8, with every slice but trx 0 off until wanted (§3).
- **A slice** takes the same commands as trx 0, with its own index: it tunes (`vfo`, `dds`, `if`), has its own mode, filter and the rest of trx 0's receive settings, and its own audio (`audio_start:<trx>`, RX_AUDIO blocks with `receiver` = the index).
- **One transmitter.** Keying index K (`trx:<K>,true`, `tune:<K>,true`) makes slice K the one the transmitter uses, if it isn't already (a FlexRadio's TX slice), and transmits on its frequency, with its mode and transmit settings. B14 applies across all the slices: while one client owns TX, a key-up on any index from another client is refused with `busy`. A slice that can't transmit says so (§3).
- **Shared and lasting.** A slice is the radio's state, not the connection's. Two clients choosing the same index share that slice, as two clients share trx 0 today, and it stays as it was left after its last client goes. (The exception is a port where each connection has a transceiver of its own, §6.)
- **What TCI-X clients learn from the manifest.** A slice that can do all trx 0 does needs no `cap:trx<K>` lines: with none, index K takes everything trx 0 offers. A server lists `cap:trx<K>.<command>` lines only where an index differs, and then they say exactly what it takes, as in drafts/second-receiver.md §2.

## 3. Slices that differ

- **Receive only:** `cap:trx<K>,r,info,receive_only`. It never transmits: `trx:<K>,true` and `tune:<K>,true` are refused with `unsupported`.
- **Fewer commands:** `cap:trx<K>.<command>` lines, as in drafts/second-receiver.md, list what that index takes. A command for index K that K's lines don't list is refused with `unsupported` (a base client's is ignored); it is never done to trx 0 instead.
- **Off until wanted:** a slice that costs the server work only while it runs, such as one cut from a direct-sampling receiver's capture, may be off until a client wants it. `cap:trx<K>.rx_enable,rw,bool` says index K has the switch, and `rx_enable:<K>,<bool>` sets and reports it. (Thetis's TCI server sends `rx_enable` for its receivers at connect, though the TCI 2.0 document doesn't list it.)
  - **Off,** the slice sends no audio blocks and no S-meter reading, and costs the server nothing. It keeps its frequency, mode and settings, and takes changes to them.
  - **The radio's state,** as the slice is (§2): every client is told, base clients too (`rx_enable:<K>,false` in their greeting), changes are pushed to all of them, and changing it needs control of the radio (§4.4).
  - **Asking for its audio turns it on.** A base client that chooses an index (WSJT-X's RX2) sends no `rx_enable`, so `audio_start:<K>` for a slice that's off turns it on, and the server pushes `rx_enable:<K>,true` to everyone. This needs no control of the radio: it changes nothing another client hears or sees. Nothing turns a slice off but `rx_enable:<K>,false`; it stays on after its last listener goes (§2).
  - **Not turned off under a listener.** A slice is shared (§2), so `rx_enable:<K>,false` while another connection has the slice's audio started (`audio_start:<K>`, or `audio_start:0` on the slice's own port, §5) is refused with a new `error` code, `in_use`, and the state is echoed unchanged: turning it off would silence that client. The sender's own audio doesn't count. So a client whose operator turns a slice off stops its own audio and sends `rx_enable:<K>,false`; refused with `in_use`, it has stopped listening and the slice stays on for whoever else is.
  - **trx 0 is always on:** it has no `cap:rx_enable` line, and `rx_enable:0,…` is refused with `unsupported`.
- **One front end:** where the slices share one front end (one ADC, with its attenuator, its preamplifier or gain, and its overload flag, `rx_overload`), those controls are the radio's. They are listed for trx 0 only and act on every slice; `attenuator:<K>,…` for another index is refused as any command that index doesn't list.

## 4. With a second receiver

A receive-only second receiver for TCI-X clients only (drafts/second-receiver.md), such as a separate SDR the server runs beside the radio, takes the first index after the radio's slices: index N. Base clients aren't told of it, so they still see `trx_count:N`. With a radio of one slice that's index 1, as before.

## 5. Slice ports

A program that knows only `trx 0` (one WSJT-X per band, watching several bands at once) can't choose a slice by index. For it a server may also offer a **slice port** for each slice: another listening port where `trx 0` means slice K. A slice port is a view of the same radio, not another radio:

- **The same slice.** What a client does on slice K's port is done to slice K, and clients of the main port see it as index K, and the other way round.
- **One transmitter.** B14 covers every port: while a client on any port owns TX, a key-up from any other port or index is refused with `busy`.
- **Shared settings are shared.** A setting that belongs to the radio rather than the slice is the same on every port, and a change is pushed to clients on all of them. `pa_enable`, `predistortion`, `band_filter`, the panadapter and the server's own limits (its maximum drive, a TX lock, a band plan) always belong to the radio. The transmit settings (`drive`, `tune_drive`, `mic_gain`, `comp`, `tx_bandwidth`) belong to the radio here too; only on a port of own transceivers (§6) may they belong to the transceiver.
- **One radio to a TCI-X client.** A slice port's manifest gives `trx_count:1` and says what `trx 0` is with `cap:slice,r,info,<value>`: `<K>,<N>` (slice K of the radio's N, also reachable as index K on the main port), `own` (this connection's own transceiver, §6) or `follow` (whichever transceiver keyed last, §6). So a TCI-X client knows it's looking at part of a radio. Logins and the operator rule (§4.3, §4.4) are the radio's, not the port's.

## 6. Own transceivers and follower ports

A server may also offer a port where each connection gets a transceiver of its own instead of a fixed slice, so several copies of a program that knows only `trx 0` (WSJT-X) can watch different bands at once. The HL2 TCI-X server does, and this section comes from it ([#4](https://github.com/g0kad/TCI-X/issues/4)). On such a port:

- **Opened and closed with the connection.** The transceiver opens when the connection does, as a copy of the main port's `trx 0`, and closes when it closes, including a client taken as lost (B20). It's the connection's alone: no other port or index reaches it except a follower port (below). The manifest says `trx_count:1` and `cap:slice,r,info,own`.
- **Receivers, not hardware slices.** A connection's transceiver needn't have a hardware receiver to itself: several on the same band may share one. So how many connections a server takes is its own choice, and its hardware limits how many bands are in use at once, not how many clients.
- **A retune never moves another transceiver.** A server places a retune as it likes (on the receiver it's on, another that covers it, its own moved if everyone else on it still fits, a free one), but never moves another transceiver off its frequency to make room.
- **Waiting for a receiver.** When there's no room for a retune, the server accepts it anyway, an exception to B3, and the transceiver waits: its audio goes on at the normal rate, silent, with no S-meter. The server pushes `rx_waiting:<trx>,true` to TCI-X clients (`cap:rx_waiting,r,bool`), so a client can tell the operator why the audio went quiet, and `rx_waiting:<trx>,false` once a receiver frees up and the transceiver takes it. While it waits, `trx` and `tune` are refused with a new `error` code, `waiting`. Refusing the retune would be worse: WSJT-X drops the connection on a refused retune and reconnects within a millisecond, so it loops.
- **Its own transmit settings.** A transceiver here may keep its own transmit settings, and the radio takes them when it keys from that transceiver: two copies of WSJT-X on different bands and antennas, each with its own drive. The manifest lists those it keeps with `cap:tx_own,r,info,<command>,…` (for example `drive,tune_drive,mic_gain,comp,tx_bandwidth`); any not listed are the radio's, as in §5. They're pushed only to that connection. The radio-wide settings and the server's limits still apply on top: a value past the maximum drive is refused with `range` and the current value echoed (B3); `cap:drive` already gives the maximum. B14 still covers every port.
- **Follower ports.** A server may offer a port for loggers that reads and tunes whichever transceiver keyed last (the main port's `trx 0` before any key), switching as another one keys. Its manifest says `cap:slice,r,info,follow` and `cap:trx0,r,info,receive_only`: it never transmits. It may retune another connection's own transceiver (a logger moving WSJT-X's band under it). While that transceiver is keyed, the follower's retune is treated as any other retune while transmitting: refused with `tx_active` only where it would leave the band or need another band filter.

## 7. Example

A FLEX-6400's two slices, with a separate SDR as a receive-only third receiver, to a TCI-X client:

```
trx_count:2;
…
cap:trx2,r,info,receive_only;
cap:trx2.vfo,rw,range,10000,30000000,1,hz;
cap:trx2.modulation,rw,enum,lsb,usb,cw,am;
cap:trx2.audio_start,w,action;
cap:trx2.audio_stop,w,action;
cap_end;
…
vfo:0,0,14074000;
vfo:1,0,7074000;
vfo:2,0,3573000;
```

A base client (WSJT-X choosing RX2) sees `trx_count:2`, uses trx 1 and never hears of trx 2.

An RX888 MkII (a direct-sampling receiver with no transmitter) served as four receivers, the second as a TCI-X client is told of it; the third and fourth are the same:

```
trx_count:4;
…
cap:attenuator,rw,enum,0,3,6,10,15,20,25,30;
cap:rf_gain,rw,range,0,100,1,pct;
cap:rx_overload,r,bool;
…
cap:trx1,r,info,receive_only;
cap:trx1.vfo,rw,range,10000,31000000,1,hz;
cap:trx1.modulation,rw,enum,lsb,usb,digl,digu,cw,am;
cap:trx1.audio_start,w,action;
cap:trx1.audio_stop,w,action;
cap:trx1.meter.s,r,meter,dbm,-127,-13;
cap:trx1.agc_mode,rw,enum,fast,mid,slow;
cap:trx1.rx_enable,rw,bool;
cap:trx1.rx_filter_band,rw,range,50,9000,50,hz;
…
cap_end;
…
vfo:1,0,14200000;
modulation:1,usb;
rx_enable:1,false;
```

A base client is told `trx_count:4`, each receiver's `vfo` and `modulation`, and `rx_enable:1,false` to `rx_enable:3,false`. One that sends only `audio_start:1` is answered `audio_start:1;rx_enable:1,true;` and hears it.

## 8. Open points

- **New names for the main document.** `rx_waiting`, the `waiting` error code and `cap:tx_own` (§6), and the `in_use` error code (§3), go into §5 when this draft does.
- **Split across slices:** receiving on one index and transmitting on another, as ExpertSDR's "RX2 to TX" does, is left out for now: each transceiver's own VFO A and B with `split_enable` covers what WSJT-X and loggers ask for. It can be added later if a client needs it.
