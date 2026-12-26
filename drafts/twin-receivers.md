# TCI-X draft: two receivers in one radio, as equals

*Draft, not part of TCI-X 1.0. First written 19 Dec 2026. For radios whose two receivers are both full receivers of the radio's own, with one set of controls that acts on whichever is selected: the Icom IC-7110 (Main and Sub) and the Yaesu FTX-1 (MAIN and SUB sides) to begin with. The reference server is KADRAD's hub, the reference client KADRAD. Comments are welcome before this goes into a minor version.*

## 1. Why

[drafts/second-receiver.md](second-receiver.md) gives a radio a second receiver as `trx 1`: a lesser one beside the radio (an SDR on its IF), with what it offers listed under `cap:trx1.…`. A client shows it as an extra strip under the radio's own controls.

Some radios have two receivers that are equals. On the radio there are two readouts, one selected, and the one set of knobs acts on the selected one. The operator moves between them, and chooses which band transmits. Shown as a radio and a strip, the second one is short of the controls it needs (a 2 m receiver's squelch, tone and duplex), and the client has no way to show which one the radio has selected or which one transmits.

This draft adds three things to the second-receiver draft's `trx 1`: that the two are equals, which one the radio has selected, and which one transmits. With [TCI-X §5.2](../TCI-X.md) `rx_exchange` (moving one receiver's band onto the other), a client can then work such a radio as its own controls do. For a program that knows only `trx 0`, §2.6 adds a port for each band.

## 2. On the wire

### 2.1 Equals

`cap:twin,r,info,<trx>,<trx>` before `cap_end`: the receivers listed are equals of one radio. So far always `0,1`.

- Each still has its own lines, as the second-receiver draft: trx 0's as usual, trx 1's as `cap:trx1.<command>,…`. A server lists for each as much as the radio lets it set and read for that receiver. Where the radio has one control for both (one AF gain knob, one attenuator for both bands), it is listed for trx 0 only and acts as the radio's does.
- `cap:trx1,r,info,…` stays. Its `receive_only` fact means trx 1 never transmits; a radio whose second receiver's band can transmit leaves it out, and `tx_trx` (§2.3) says when it does.
- **Indexes stay fixed.** trx 0 is the radio's first receiver (the IC-7110's Main, the FTX-1's MAIN), trx 1 its second, for the whole connection. `rx_exchange` moves frequencies and settings between them, not the indexes, so a program that only knows trx 0 stays on the first receiver.
- Base clients see the radio as before: `trx_count:1` and trx 0 (as the second-receiver draft).

### 2.2 The selected receiver

`rx_select:<trx>`, offered as `cap:rx_select,rw,enum,0,1`: which receiver the radio has selected, the one its own panel acts on and shows as selected.

- Sent by a client to select a receiver on the radio. Echoed, and pushed whenever the selection changes, the operator's presses on the radio included.
- Selecting is the operator's act, needing control of the radio (§4.4) like any other change. It moves nothing else.
- A client that presents both receivers as one panel should make the panel act on the selected one, so the radio and the client agree.
- **Commands for the receiver that isn't selected** are the ordinary trx-indexed ones. Where the radio can only reach a receiver while it's selected (the IC-7110 has no command addressed to the other band), the server may select it for the moment the command takes and then select the first again. The radio's panel shows that. A server shouldn't move the selection when a command can reach the receiver without it.
- Its readings may be older than the selected receiver's (a server that reads it by moments of selection does so every few seconds).
- A server implementing this doesn't refuse commands with `other_receiver` (§5.1) because the operator has selected a receiver: selecting one is no longer something it can't serve.

### 2.3 The receiver that transmits

`tx_trx:<trx>`, offered as `cap:tx_trx,r,enum,0,1`, or `rw` where a client may choose: which receiver's band transmits now, split included where the radio's split transmits on the other receiver. Pushed on change.

- `tx_frequency` (B9a) keeps giving where it will transmit, on the receiver named here.
- Read-only where the radio decides (the IC-7110 transmits on the Main: there `tx_trx` is 0, except in split, and `rx_exchange` is how the operator moves another band onto the Main). A client then offers `rx_exchange` for "transmit on this band".
- `rw` where the radio has a setting for it (the FTX-1's `FT`/`ST`). Refused while transmitting (`tx_active`). A server may keep it read-only where changing it has effects outside the radio (the FTX-1's SPA-1 switches its relays).

### 2.4 Off

A second receiver that the radio can turn off (the IC-7110's Dualwatch) has `cap:trx1.rx_enable,rw,bool`, as in [drafts/slices.md](slices.md) §3: `rx_enable:1,false` turns it off at the radio. Off, it sends no audio or S-meter reading. Selecting it while it's off turns it on first (the IC-7110 selects its Sub only with Dualwatch on); where the radio can't, it's refused (`error:rx_select,radio`).

### 2.5 Audio

Each receiver's audio is its own stream: `audio_start:0` and `audio_start:1`, as the second-receiver draft, whatever is selected. Where the radio gives the two on one card's two channels (the IC-7110's USB codec: the Main left, the Sub right), the server sends each as its own stream.

### 2.6 A port for each band

Indexes stay fixed (§2.1), so a program that knows only `trx 0` stays on the first receiver, and an exchange (`rx_exchange`, or the operator's on the radio) changes the band under it: it was decoding 20 m and is now on 2 m, and its next transmission would go out there. For such a program (a WSJT-X on each band) a server may also offer a **band port** for each of the radio's bands: another listening port where `trx 0` is one band, on whichever receiver has it. A band port is a view of the same radio, not another radio, as a slice port is ([drafts/slices.md](slices.md) §5).

- **A band** here is a fixed part of the radio's coverage that is on one receiver or the other: the IC-7110's HF, 50 and 70 MHz on one, its 144 and 430 MHz on the other, either way round. The port's manifest gives `trx_count:1` and `cap:band_port,r,info,<low_hz>,<high_hz>`, so a TCI-X client knows it's looking at one band of a radio, and `vfo_limits` are the band's. It has no `cap:twin`, `cap:trx1…`, `cap:rx_select` or `cap:rx_exchange`.
- **The port follows its band.** When the receivers exchange, by a client on the main port or on the radio itself, the server serves the port from the other receiver. Its clients are sent nothing for that but a change of `tx_enable` (below): the frequency, the mode, the settings and the audio are the same band's as before. The main port is unchanged by this draft: there the band is index 0 or 1 by turns, and what a client does to it on either port shows on the other.
- **Tuning stays in the band.** A frequency outside it is refused with `range` and the dial echoed (B3), so a program can't take its receiver onto the other band.
- **Reaching the band** is as for any receiver (§2.2): where it's on the receiver that isn't selected, the server may select that one for the moment a command takes. The selection the main port's clients are told (`rx_select`) doesn't change. A command that would change nothing (the frequency or mode the band already has) should send nothing to the radio, so a program that repeats itself doesn't move the radio's panel.
- **The operator's on the main port only:** the selection, the exchange, turning a receiver on or off (§2.4), and whatever is the radio's and not the band's. A band port doesn't list them, and refuses them with `unsupported`. A server shouldn't turn on a receiver the operator has turned off because a band port has a listener.
- **A band that's away** (the operator has put both receivers on the other band's side, or the receiver that has it is off): the port stays connected and its audio goes on at the normal rate, silent, with no S-meter reading; changes and key-ups are refused with `waiting`, and `tx_enable` is `false`. TCI-X clients are told with `rx_waiting:0,<bool>` (`cap:rx_waiting,r,bool`; the line and the code are the slices draft's §6), so a client can say why the audio went quiet. The band comes back by itself.
- **Transmitting.** A band port whose band can transmit says `receive_only:false`, and base TCI's `tx_enable:0,<bool>` says whether it may now: `true` while its band is on the receiver that transmits (`tx_trx`, §2.3). It's sent at connect and pushed on every change, to base clients too.
  - While it's `false`, `trx:0,true`, `tune:0,true` and CW text are refused: a base client gets `trx:0,false` back, a TCI-X client also `error:<command>,tx_band`, a new code. A key-up is never left waiting for the band to come round.
  - The server makes this check at the key-up with all its others, and on the radio's own answer where the radio gives one: an exchange made on the radio a moment before may not have reached the server's state (`tx_where`).
  - While it's `true` the port keys as any `trx 0`: it transmits on its band, `tx_frequency` is the band's, and the transmit settings and TX meters the server gives a band port are its band's. An over keyed from the main port on this band shows on its band port as `trx:0,true`, since it's the same transmitter on the same band; the other band's port is sent nothing.
  - A server that serves band ports for listening only says `receive_only:true` there and never sets `tx_enable`.
- **One transmitter.** B14 covers every port, as for slice ports: while a client on any port owns TX, a key-up from any other is refused with `busy`, and only the owner's unkey, disconnection or timeout ends the over. Logins, the operator rule and who may connect (§4.3, §4.4) are the radio's, not the port's.

## 3. Example: the IC-7110, Main on HF, Sub on 2 m

```
cap:twin,r,info,0,1;
cap:rx_select,rw,enum,0,1;
cap:tx_trx,r,enum,0,1;
cap:rx_exchange,rw,action;
cap:trx1,r,info;
cap:trx1.vfo,rw,range,30000,470000000,1,hz;
cap:trx1.modulation,rw,enum,lsb,usb,am,cw,cwr,rtty,rttyr,nfm,wfm,dv;
cap:trx1.squelch,rw,range,0,100,1,pct;
cap:trx1.tone,rw,enum,off,tone,tsql;
cap:trx1.duplex,rw,enum,simplex,minus,plus;
cap:trx1.rx_enable,rw,bool;
cap:trx1.meter.s,r,meter,dbm,-127,-13;
cap:trx1.audio_start,w,action;
cap:trx1.audio_stop,w,action;
cap_end;
…
vfo:0,0,7074000;
vfo:1,0,145625000;
modulation:1,nfm;
rx_select:0;
tx_trx:0;
```

The operator touches the 2 m readout: the client sends `rx_select:1`, and the radio's panel now shows the Sub selected. To transmit on 2 m the client sends `rx_exchange:0`: then `rx_exchange:0` (the exchange is done), `vfo:0,0,145625000`, `vfo:1,0,7074000` and so on are pushed, and `tx_trx` stays 0. The same lines come when the operator exchanges the two on the radio itself (the IC-7110's M/S key held).

## 4. Example: the FTX-1

```
cap:twin,r,info,0,1;
cap:rx_select,rw,enum,0,1;
cap:tx_trx,r,enum,0,1;
…
rx_select:1;
tx_trx:0;
```

SUB selected on the radio, the transmitter on MAIN.

## 5. Example: the IC-7110's VHF/UHF band port

The radio of §3, with its 144 and 430 MHz band on a port of its own, to a TCI-X client. The band is on the Sub:

```
device:Icom IC-7110 V/U band;
receive_only:false;
trx_count:1;
vfo_limits:100000000,470000000;
…
cap:band_port,r,info,100000000,470000000;
cap:rx_waiting,r,bool;
cap_end;
…
vfo:0,0,144174000;
modulation:0,digu;
tx_enable:0,false;
```

A WSJT-X here decodes 2 m while the operator works HF on the main port. If it keys now it gets `trx:0,false` (and a TCI-X client `error:trx,tx_band`). The operator exchanges the two receivers to answer a call on 2 m: the main port's clients get `rx_exchange:0` and both receivers' new lines (§3); this port gets only `tx_enable:0,true`, and the HF band's port `tx_enable:0,false`. The program's dial and audio haven't moved, and its next key-up transmits on 2 m. `vfo:0,0,14074000` sent here is refused with `range`.

## 6. Open points

- **Band ports (§2.6):** `cap:band_port` and the `tx_band` error code go into the main document when this draft does; `rx_waiting` and `waiting` with the slices draft. Not settled: what a server does if the radio lets its operator exchange the receivers while it transmits (the over's band would change under the program that keyed); a panadapter on a band port, where the radio has one scope to share; and whether a client should be told which receiver has its port's band.

- More than two equals (a radio with three bands): the lines take any indexes, but no such radio is in hand.
- Settings the radio keeps per band rather than per receiver: after `rx_exchange` they travel with the band, which the pushed state shows. What a client keeps per band (its level in a mix) travels on the server's `rx_exchange` push ([§5.2](../TCI-X.md)).
- Whether a client may choose `tx_trx` on the FTX-1 is the station's decision (its SPA-1), not the protocol's.
