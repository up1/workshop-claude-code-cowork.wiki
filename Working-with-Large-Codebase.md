# Working with Large Codebase


## [RTK](https://github.com/rtk-ai/rtk)
* CLI proxy to reduce token

Flow
```
AI Agent -> Bash tool -> large CLI result -> RTK proxy -> Filtered CLI result -> Add to Context -> LLM provider
```


```
$rtk gain --daily
```