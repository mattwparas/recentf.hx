# recentf.hx

Recent files picker plugin for helix

## Installation

```shell
forge pkg install --git https://github.com/mattwparas/recentf.hx.git
````

## Usage

```scheme
(require "recentf-hx/recentf.scm")

;; Add this to your init.scm
(recentf-snapshot)
```

Open the picker with `:recentf-open-files`
