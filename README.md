# bfx-facs-interval

Interval facility for `bfx-svc-boot-js` workers. It runs functions at fixed intervals and tracks them by key. When the worker stops, the facility clears the intervals it still tracks.

## Install

```sh
npm install @bitfinex/bfx-facs-interval
```

## Usage

Register the facility in the worker's `init()` and use it after the facilities have started. The sample shows only the parts of a worker class that use the facility:

```js
const WrkBase = require('@bitfinex/bfx-wrk-base')
const async = require('async')

class MyWorker extends WrkBase {
  init () {
    super.init()

    this.setInitFacs([
      ['fac', '@bitfinex/bfx-facs-interval', '0', '0', {}, 0]
    ])
  }

  _start (cb) {
    async.series([
      next => { super._start(next) },
      next => {
        this.interval_0.add('heartbeat', () => { console.log('alive') }, 30000)
        next()
      }
    ], cb)
  }
}
```

The facility is available on the worker as `interval_<label>`, where the label is the fourth item of the `setInitFacs` entry. It has no options of its own and no config file.

## Methods

| Method | Description |
|---|---|
| `add(k, f, w)` | Calls `f` every `w` ms under the key `k` and returns `true`. A `w` above 2147483647 (2^31 - 1) is not added and returns `false`. |
| `del(k)` | Clears the interval stored under `k`. An unknown key is ignored. |

`f` is called without arguments and its result is not awaited, so an async `f` that takes longer than `w` overlaps with its next run. A tick is skipped while the worker is not active yet, which is the case until its `_start0` step has finished.

To replace an interval, call `del(k)` before `add`.
