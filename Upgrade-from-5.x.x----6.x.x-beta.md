[Changelog](https://github.com/nfl/react-helmet/compare/5.2.0...release/6.0.0-beta)

## Major Features:

- [Bundle helmet using rollup (remove webpack)](https://github.com/nfl/react-helmet/commit/20ea3858f503ec521ad5b1facdac5816a0019317)
- [Remove deep-equal in favor of react-fast-compare](https://github.com/nfl/react-helmet/commit/1803f678b9d38b5ae91961ea13ea1c7fa7c9afe8)


## Breaking Change:

There is no longer a default export:

use
```
import { Helmet } from "react-helmet"
```
instead of

```
import Helmet from "react-helmet"
```