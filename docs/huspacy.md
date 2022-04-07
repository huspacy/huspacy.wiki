<!-- markdownlint-disable -->

<a href="../huspacy#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `huspacy`





---

<a href="../huspacy/download#L15"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `download`

```python
download(model_name: str = 'hu_core_news_lg', version: str = 'main') → None
```

Downloads a HuSpaCy model 

**Args:**
 
 - <b>`model_name`</b> (str):  model name 
 - <b>`version`</b> (str):  model version 



**Returns:**
 


---

<a href="../huspacy/load#L31"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `load`

```python
load(
    name: Union[str, Path] = 'hu_core_news_lg',
    vocab: Union[Vocab, bool] = True,
    disable: Iterable[str] = [],
    exclude: Iterable[str] = [],
    config: Union[Dict[str, Any], Config] = {}
) → Language
```

Load a HuSpaCy model 



**Args:**
 
 - <b>`name`</b> (str):  model name 
 - <b>`vocab`</b> (Vocab):  A Vocab object. If True, a vocab is created. 
 - <b>`disable`</b> (Iterable[str]):  Names of pipeline components to disable. Disabled pipes will be loaded but they  won't be run unless you explicitly enable them by calling nlp.enable_pipe. 
 - <b>`exclude`</b> (Iterable[str]):  Names of pipeline components to exclude. Excluded components won't be loaded. 
 - <b>`config`</b> (Dict[str, Any] / Config):  Config overrides as nested dict or dict keyed by section values in dot notation. 



**Returns:**
 
 - <b>`Language`</b>:  The loaded nlp object 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
