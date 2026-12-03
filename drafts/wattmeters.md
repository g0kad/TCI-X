# TCI-X draft: station wattmeters

*Draft, not part of TCI-X 1.0. First written 3 Dec 2026 for KADRAD's hub, starting with the Elecraft W2. Nothing implements it yet. Comments are welcome before this goes into a minor version (as §5.18).*

## 1. Why

A station often measures power and SWR at several points in its transmit line with directional couplers of its own: after the exciter, after the amplifier, at the antenna switch, on a VHF feed. These are more trusted than the radio's own `po` and `swr` (§5.6), which measure only the radio's output, and the external amplifier's (§5.13), which measure only what leaves the amplifier.

This draft lets a server read such wattmeters and pass their readings to clients, so a client can draw them as the operator likes: a cross-needle, large digits, bars with peak hold. A station may have several, so each has an id.

The readings use the generic meter channel (§5.6), so nothing new is needed for them. What this draft adds is the description of each wattmeter, its state, and its SWR alarm.

## 2. Announcement

A server set up with wattmeters lists them, in the order a client should show them, then describes each:

```
cap:wm_list,r,info,<id>,<id>,…;
cap:wm.<id>,r,info,<maker>,<model>,<name>;
```

`<id>` is the server's short name for the wattmeter: lower-case letters, digits and `_`, at most 16 characters, fixed while the server runs (`amp_out`, `exciter`, `vhf`). `<name>` is the operator's label, percent-encoded TCI-X text (§5.1): `After%20the%20amplifier`. A server keeps the announcement while a wattmeter isn't answering; `wm_state` says whether its readings are live.

A wattmeter is announced to the radios whose transmit path it is in, as the server is set up. Its readings go on that radio's transmitter's `trx` (0, or the slice that transmits). One wattmeter may be in more than one radio's path (a shared antenna feed): each radio's clients then see it.

## 3. Readings

Each wattmeter has three meters (§5.6), named `wm_<id>_<reading>`, each with its `cap:meter.` line:

| Meter | Unit | What it reads |
|---|---|---|
| `wm_<id>_fwd` | `w` | Forward power, as the wattmeter's detector reads it (`wm.<id>.detect`, below). |
| `wm_<id>_ref` | `w` | Reflected power, by the same detector. |
| `wm_<id>_swr` | `ratio` | SWR. 1 while there's no forward power. |

The cap line's maximum is the largest power the sensor in use can read (2000 for a 2 kW coupler); a client scales its needles from it or from `wm_range` (§4), whichever is smaller. A server may add other `wm_<id>_<name>` meters, each described in the manifest: a wattmeter that reads both average and PEP at once sends `wm_<id>_fwd` as the one in `detect` and the other as `wm_<id>_fwd_avg` or `wm_<id>_fwd_pep`.

A wattmeter reads whatever RF passes through its coupler. Its readings don't depend on `trx`: a coupler on a shared feed shows another radio's transmissions too, and a client shouldn't take forward power as proof that its own radio is on the air (only `trx`, B13, says that).

**Rate.** Meters come at the interval a client asks for in `meters_enable` (§5.6). A cross-needle wants at least 20 readings a second, so a server should allow intervals down to 50 ms for wattmeter meters, and should read the wattmeter at least that often where the wattmeter's link allows. If it can't, it sends the latest reading at the client's interval and says how often it reads in `cap:wm.<id>.rate,r,info,<ms>;`. Peak hold and needle decay are the client's to draw: the server sends readings, not displays.

## 4. State and settings

```
cap:wm.<id>.detect,r,enum,avg,pep;           the detectors it can have (one for a W2 at a time)
cap:wm.<id>.sensor,r,info,<kind>,…;          the sensors fitted, in order (§4)
cap:wm.<id>.alarm,r,bool;                    it has an SWR alarm
cap:wm.<id>.alarm_reset,w,action;
cap:wm.<id>.trip,rw,range,1.1,5.0,0.1,ratio; where the trip point can be set
cap:wm.<id>.interlock,r,info,<bool>;        whether the server refuses key-ups while the alarm is on (§5)
```

| Command | Form | Notes |
|---|---|---|
| `wm_state` | `wm_state:<id>,<state>;` | Server → client, as `amp_state` (§5.13): `connected` (readings are live), `no_response` (its link is open but the wattmeter isn't answering, e.g. switched off), `unreachable` (the server can't reach its link, such as a network serial port). While it isn't `connected`, a client shows its readings as unavailable, not as zero. |
| `wm_detect` | `wm_detect:<id>,<detect>;` | Read-only. `avg` or `pep`: what `wm_<id>_fwd` and `_ref` are. |
| `wm_sensor` | `wm_sensor:<id>,<n>,<kind>;` | Read-only. The sensor in use, numbered from 1 as on the wattmeter, and its kind: `hf_200` (HF up to 200 W), `hf_2k` (HF up to 2 kW), `vhf`, or the maker's own word. `<n>` and `<kind>` are empty while it's searching between sensors and none has RF. |
| `wm_range` | `wm_range:<id>,<watts>,<auto>;` | Read-only. The full scale of the sensor's range now (2, 20, 200 or 2000 on a W2) and whether it ranges by itself (`true`/`false`). |
| `wm_alarm` | `wm_alarm:<id>,<bool>[,<text>];` | Read-only. The SWR alarm has tripped (`true`) and stays tripped until it is reset, with the wattmeter's own words as percent-encoded text if it has any. A wattmeter with a relay in the amplifier's key line (the W2's PTT RY) has then opened it. |
| `wm_alarm_reset` | `wm_alarm_reset:<id>;` | Action, where announced: resets a tripped alarm. The push of `wm_alarm:<id>,false` is the answer. Allowed while transmitting (if the SWR is still high it trips again). |
| `wm_trip` | `wm_trip:<id>,<swr>;` | The SWR at which the alarm trips, where announced. A write is refused with `range` outside the cap line. A server may announce it `w` only, for a wattmeter that can set it but not read it without changing it; the client then shows no value until it has set one. |

Every write is refused with `device` while the wattmeter isn't `connected`.

The settings a wattmeter keeps in its own memory (which sensor, average or PEP, its ranges, its calibration) are set up on the wattmeter or on the server, not from a client: some wattmeters (the W2) store each change in memory that wears out, so a server shouldn't change them in normal running.

## 5. TX interlock

Where `cap:wm.<id>.interlock` says `true`, the server refuses `trx` and `tune` with `interlock` (§5.1) on every radio whose path includes the wattmeter while its alarm is on, with text saying so (`error:trx,interlock,SWR%20alarm%20on%20After%20the%20amplifier`). It's a software interlock: a wattmeter's own relay (where wired) acts at once, while the server sees the alarm only when it next reads the wattmeter. A server may unkey a radio when the alarm trips during an over, and says so with `error:trx,interlock,<why>` and the unkey.

A server may also trip `wm_alarm` itself, from an SWR limit of its own, for a wattmeter that has no alarm; `alarm_reset` then clears the server's alarm.

## 6. Example

A station with a W2 after the amplifier (2 kW coupler on sensor 1, a 200 W one on sensor 2 at the exciter, searching between them) and the alarm wired to the amplifier's key line:

```
cap:wm_list,r,info,station;
cap:wm.station,r,info,Elecraft,W2,Shack%20W2;
cap:wm.station.detect,r,enum,pep;
cap:wm.station.sensor,r,info,hf_2k,hf_200;
cap:wm.station.alarm,r,bool;
cap:wm.station.alarm_reset,w,action;
cap:wm.station.trip,w,range,1.1,5.0,0.1,ratio;
cap:wm.station.interlock,r,info,true;
cap:wm.station.rate,r,info,40;
cap:meter.wm_station_fwd,r,meter,w,0,2000;
cap:meter.wm_station_ref,r,meter,w,0,2000;
cap:meter.wm_station_swr,r,meter,ratio,1,5,3;
```

then, after `cap_end`:

```
wm_state:station,connected;
wm_detect:station,pep;
wm_sensor:station,1,hf_2k;
wm_range:station,2000,true;
wm_alarm:station,false;
```

and while transmitting, at the client's interval:

```
meter:0,wm_station_fwd,812.5;
meter:0,wm_station_ref,6.1;
meter:0,wm_station_swr,1.19;
```

## 7. Open points

- **Peak and average together.** A wattmeter that reads one at a time (the W2) can't give a true cross-needle of both. A server could derive the other (an average from PEP readings smoothed over a second); this draft doesn't, so a client never shows a derived number as a measured one.
- **Wattmeters without a radio.** A wattmeter on a line no radio here keys (a second station's) has nowhere to be announced. A radio-less port for station devices is left for later.
- **Base clients.** Wattmeters are TCI-X only; base `tx_sensors` keep the radio's own readings.
