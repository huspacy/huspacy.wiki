Module huspacy
==============

Functions
---------

    
`download(model_name: str = 'hu_core_news_lg', version: str = 'main') ‑> None`
:   Downloads a HuSpaCy model
    Args:
        model_name (str): model name
        version (str): model version
    
    Returns:

    
`load(name: Union[str, pathlib.Path] = 'hu_core_news_lg', vocab: Union[spacy.vocab.Vocab, bool] = True, disable: Iterable[str] = [], exclude: Iterable[str] = [], config: Union[Dict[str, Any], thinc.config.Config] = {}) ‑> spacy.language.Language`
:   Load a HuSpaCy model
    
    Args:
        name (str): model name
        vocab (Vocab): A Vocab object. If True, a vocab is created.
        disable (Iterable[str]): Names of pipeline components to disable. Disabled pipes will be loaded but they
            won't be run unless you explicitly enable them by calling nlp.enable_pipe.
        exclude  (Iterable[str]): Names of pipeline components to exclude. Excluded components won't be loaded.
        config (Dict[str, Any] / Config): Config overrides as nested dict or dict
        keyed by section values in dot notation.
    
    Returns:
        Language: The loaded nlp object