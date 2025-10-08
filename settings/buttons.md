###Вариации кнопок в проекте шаблоны :

`<button data-openpopup="popup_for_form" class="button button-filled-primary button-accent">
<span class="icon-ic24-edit"></span>
<span>Оставить отзыв</span>         
</button>`

`<a href="/" class="button button-filled-primary button-accent">
<span class="icon-ic24-edit"></span>
<span>Оставить отзыв</span>         
</a>`

###Элементы внутри:

* `span` - текст кнопки
* `span[class^="icon-"], span[class*=" icon-"]` - иконка, которая идет внутрь кнопки. Все иконки такого типа прегенерятся в шрифт


* ###Вариации расположения контента внутри кнопки:
Иконки для кнопок в отдельном шрифтовом файле

* иконка + текст
* текст + иконка
* иконка + текст + иконка
* текст
* иконка

####По визуалу:

Кнопки доступные для выбора пользователя:
* `button-accent` - кнопки акцентного брендового цвета
* `button-neutral` - кнопки нейтрального брендового цвета

* `button-banner` - кнопки использующиеся в баннере с картинкой

####По назначению:
* `button-filled-primary`- яркая акцентная кнопка call to action
* `button-filled-secondary`- основная кнопка контрастного цвета
* `button-outlined-primary` - второстепенная менее контрастная кнопка
* `button-link-primary` - кнопка-ссылка без базового бекграунда


Системные кнопки, использующиеся на сайте:
* `button-critical` - кнопки к критическим сообщениям (красные)
* `button-warning` - кнопки для предупреждений (желтые)
* `button-info` - кнопки для информационных сообщений (синие)
* `button-success` - кнопки к сообщениям об успехе (зеленые)
