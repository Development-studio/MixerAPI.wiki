### Set script's target API version
MixerAPI is designed to provide backwards compatibility for scripts. It means that you can use older API version with newest versions of scripts without rewriting these scripts

Latest API version is now `1.0.0`

```JS
TargetVersion.set(apiVerMaj, apiVerMin, apiVerRev)
```
API version: `1.0.0`

* Parameter:
> * apiVerMaj: `Integer` - API version major
> * apiVerMin: `Integer` - API version minor
> * apiVerRev: `Integer` - API version revision
##### Example:
```JS
const api = require('./MixerAPI.js')

api.TargetVersion.set(1, 0, 0)
```