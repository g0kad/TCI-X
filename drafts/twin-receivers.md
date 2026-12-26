# TCI-X draft: two receivers in one radio, as equals

*Draft, not part of TCI-X 1.0. First written 19 Dec 2026. For radios whose two receivers are both full receivers of the radio's own, with one set of controls that acts on whichever is selected: the Icom IC-7110 (Main and Sub) and the Yaesu FTX-1 (MAIN and SUB sides) to begin with. The reference server is KADRAD's hub, the reference client KADRAD. Comments are welcome before this goes into a minor version.*

## 1. Why

[drafts/second-receiver.md](second-receiver.md) gives a radio a second receiver as `trx 1`: a lesser one beside the radio (an SDR on its IF), with what it offers listed under `cap:trx1.…`. A client shows it as an extra strip under the radio's own controls.

Some radios have two receivers that are equals. On the radio there are two readouts, one selected, and the one set of knobs acts on the selected one. The operator moves between them, and chooses which band transmits. Shown as a radio and a strip, the second one is short of the controls it needs (a 2 m receiver's squelch, tone and duplex), and the client has no way to show which one the radio has selected or which one transmits.

This draft adds three things to the second-receiver draft's `trx 1`: that the two are equals, which one the radio has selected, and which one transmits. With [TCI-X §5.2](../TCI-X.md) `rx_exchange` (moving one receiver's band onto the other), a client can then work such a radio as its own controls do.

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

## 5. Open points

- More than two equals (a radio with three bands): the lines take any indexes, but no such radio is in hand.
- Settings the radio keeps per band rather than per receiver: after `rx_exchange` they travel with the band, which the pushed state shows. What a client keeps per band (its level in a mix) travels on the server's `rx_exchange` push ([§5.2](../TCI-X.md)).
- Whether a client may choose `tx_trx` on the FTX-1 is the station's decision (its SPA-1), not the protocol's.
