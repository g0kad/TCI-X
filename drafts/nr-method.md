# TCI-X draft: choosing the noise reduction method

*Draft, not part of TCI-X 1.0. First written 15 Dec 2026, from a proposal by the author of the HL2 TCI-X server (hl2-tcix). That server is to serve it, and the KADRAD client shows it as a key beside NR; the two haven't been tried together yet. Comments are welcome before this goes into §5.3.*

## 1. Why

A server can have more than one way of reducing noise on a receiver, of which one runs at a time: a spectral method, a neural network such as RNNoise, the same network trained on another kind of noise. They suit different conditions, so the operator needs to choose between them from the client.

Base TCI switches noise reduction on and off (`rx_nr_enable`), and TCI-X adds its level (`rx_nr_level`). Neither says which method is meant. `rx_nr_lms_enable` (§5.3) isn't this: it's a second noise reduction that runs alongside the first, as on a FlexRadio.

## 2. On the wire

| Command | Form | Notes |
|---|---|---|
| `rx_nr_method` | `rx_nr_method:<trx>,<name>;` | Which method `rx_nr_enable` switches on, from the manifest's enum, e.g. `cap:rx_nr_method,rw,enum,spectral,rnnoise,rnnoise_hl2;`. |

- **Setting it.** The method can be set with noise reduction on or off. With it on, the change is heard at once. Setting the method doesn't switch noise reduction on or off.
- **Pushed on change**, as `rx_nr_level` is: to every TCI-X client, whoever made the change, the server's own page included.
- **The level.** `rx_nr_level` keeps its 0 to 100. How a level maps onto each method is the server's business. Where each method keeps a level of its own, the server pushes `rx_nr_level` again after the method changes, as it pushes `agc_time` after `agc_mode`.
- **A value the enum lacks** is refused: `error:rx_nr_method,range` and an echo of the current value (B3).
- **One method.** A server with one method doesn't announce the command, and a client without the control is unaffected.
- **The list can change** while the server runs (a model is installed): the server sends the cap line again.
- **Names** are the server's own tokens, in lower case with digits and underscores. A client may show them as they come, or show a friendlier label for a name it knows.

## 3. Example

A Hermes Lite 2 server with three methods, the third offered only while its model is installed:

```
cap:rx_nr_enable,rw,bool;
cap:rx_nr_level,rw,range,0,100,1,pct;
cap:rx_nr_method,rw,enum,spectral,rnnoise,rnnoise_hl2;
…
rx_nr_enable:0,true;
rx_nr_level:0,60;
rx_nr_method:0,spectral;
```

The operator chooses RNNoise:

```
→ rx_nr_method:0,rnnoise;
← rx_nr_method:0,rnnoise;
```

## 4. Open points

- **Shared names.** Whether the spec should list names that mean the same on every server (`spectral`, `rnnoise`, `lms`), so that a client can label them without knowing the server.
- **The level per method.** Whether servers will keep one level for all methods or one each; the draft allows both.
- **A second receiver or slice.** Its method would be listed as `cap:trx<K>.rx_nr_method` like any other command for it; nothing has tried that.
