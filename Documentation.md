## Navigation:

* [Gacha Help](https://github.com/Wuthery/WuWaImaGen.py/wiki/Gacha)
* [Example Code](https://github.com/Wuthery/WuWaImaGen.py/tree/main/Example)
* [Example Generation](https://github.com/Wuthery/WuWaImaGen.py/tree/main/Example/Generation)


## ClientWuWa:

`ClientWuWa` - Main Class

### Argument:
* `assets` - Save generation assets to the device. | Type: `bool` | Default: `False`


## Method ``get_gacha_info()``:
> A method that allows you to calculate your history and generate a gacha card
* [Example](https://github.com/Wuthery/WuWaImaGen.py/blob/main/Example/ExampleConvene.py)
* [Card](https://github.com/Wuthery/WuWaImaGen.py/blob/main/Example/Generation/ExampleConvene.png)
### Argument:
* `link` - Story Log Link | Type: `str`
* `gacha_id` - Id gacha_id from 1 to 7 [Example](https://github.com/Wuthery/WuWaImaGen.py/wiki/Gacha#how-to-determine-gacha_id) | Type: `Union[int,str]` | Default: `None`
* `lang` - The language in which to return the result [Example](https://github.com/Wuthery/WuWaImaGen.py/wiki/Gacha#what-languages-does-it-support) | Type: `str` | Default: `en`
* `generator` - Generate a card or not | Type: `bool` | Default: `False`
* `art` -  Link to custom image, if empty will be selected from the standard ones. | Type: `str` | Default: `None`

## Method ``get_event_info()``:
> A method that allows you to calculate your history and generate a gacha card
* [Example](https://github.com/Wuthery/WuWaImaGen.py/blob/main/Example/ExampleEvent.py)
* [Card](https://github.com/Wuthery/WuWaImaGen.py/blob/main/Example/Generation/ExampleEvent.png)
### Argument:
* `generator` - Generate a card or not | Type: `bool` | Default: `False`



