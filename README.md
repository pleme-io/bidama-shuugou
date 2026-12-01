# bidama-shuugou

shuugou (集合): sets — union, intersection, subset

shuugou (集合): a blue bidama: sets — union, intersection, subset

## Use

In a project's Bluefile:

```
source("bidama-shuugou", "github:pleme-io/bidama-shuugou", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("shuugou", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/shuugou/shuugou.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/shuugou` with its history.
