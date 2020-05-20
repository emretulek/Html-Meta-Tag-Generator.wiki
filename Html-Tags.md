Html etikleri oluşturmanıza yardımcı olur. [Tag::class](https://github.com/emretulek/Html-Meta-Tag-Generator/wiki/Tag-Class) sınıfnın tüm methadlarını kullanabilirsiniz.

### Html::tag
> Html::tag(string $tagName, string $text = null)
```php
echo Html::tag('h1', 'text');
```
_Html Çıktısı_
```html
<h1>text</h1>
```
***
```php
echo Html::tag('div', 'text')
    ->addClass("wrapper")
    ->attr('id', 'id1');
```
_Html Çıktısı_
```html
<div class="wrapper" id="id1">text</div>
```
### Html::input
> input(string $type, string $name, string $value = null)
```php
echo Html::input("text", "Ad Soyad")->addClass('form-control');
```
_Html Çıktısı_
```html
<input type="text" name="Ad Soyad" class="form-control"/>
```

### Html::file
> file(string $name, $multiple = false)
```php
echo Html::file("file", true)->attr("accept", "image/*");
```
_Html Çıktısı_
```html
<input type="file" name="file[]" multiple="multiple" accept="image/*"/>
```

### Html::select
> Html::select(string $name, array $options, string $selectedOption = null, $multiple = false)
```php
$countries = [
    "turkey" => "Türkiye",
    "usa" => "ABD",
    "italy" => "İtalya",
    "Asya" => [ // optgroup
        "Chine" => "Çin",
        'Iraq' => "Irak"
    ]
];

echo Html::select("countries", $countries, 'usa');
```
_Html Çıktısı_
```html
<select name="countries">
  <option value="turkey">Türkiye</option>
  <option value="usa" selected="selected">ABD</option>
  <option value="italy">İtalya</option>
  <optgroup label="Asya">
    <option value="Chine">Çin</option>
    <option value="Iraq">Irak</option>
  </optgroup>
</select>
```


### Html::checkbox
> Html::checkbox(string $name, string $value = null, $checked = false)
```php
$checkedValue = "2";

echo Html::checkbox("checkbox1", "1", $checkedValue);
echo Html::checkbox("checkbox1", "2", $checkedValue);
echo Html::checkbox("checkbox1", "3", $checkedValue);
echo Html::checkbox("checkbox1", "4", $checkedValue);
```
_Html Çıktısı_
```html
<input type="checkbox" name="checkbox1" value="1"/>
<input type="checkbox" name="checkbox1" value="2" checked="checked"/>
<input type="checkbox" name="checkbox1" value="3"/>
<input type="checkbox" name="checkbox1" value="4"/>
```

### Html::radio
> Html::radio(string $name, string $value = null, $checked = false)
[Html::checkbox](#htmlcheckbox)

### Html::a
> Html::a(string $href, string $text, string $target = null)
```php
echo Html::a("http://github.com", "Git hub");
```
_Html Çıktısı_
```html
<a href="http://github.com">Git hub</a>
```

### Html::img
> Html::img(string $src, string $alt = "")
```php
echo Html::img("http://github.com/image.jpg", "Git hub");
```
_Html Çıktısı_
```html
<img alt="Git hub" src="http://github.com/image.jpg"/>
```

### Html::picture
> Html::picture(string $src, string $alt, array $datasets = [])
```php
$dataset = [
    'min-width:600px' => 'image2.jpg',
    'min-width:1200px' => 'image3.jpg'
];

echo Html::picture("http://github.com/image1.jpg", "Git Hub", $dataset);

```
_Html Çıktısı_
```html
<picture >
<source media="(min-width:600px)" srcset="image2.jpg"/>
<source media="(min-width:1200px)" srcset="image3.jpg"/>
<img alt="Git Hub" src="http://github.com/image1.jpg"/>
</picture>
```

#### Tag::append, Tag::prepend örnek

```php
echo Html::tag("label", "Label Text: ")
    ->append(Html::checkbox("checkboxname", "checkboxvalue", true));

echo Html::tag("label", " Label Text")
    ->prepend(Html::checkbox("checkboxname", "checkboxvalue", true));
```
```html
<label >Label Text: <input type="checkbox" name="checkboxname" value="checkboxvalue" checked="checked"/></label>
<label ><input type="checkbox" name="checkboxname" value="checkboxvalue" checked="checked"/> Label Text</label>
```

### Yardımcı Tag methodları:
```php
Tag::text(string $text = null)
Tag::html(string $html = null)
Tag::val(string $value = null)`
Tag::attr($attributes, string $value = null)
Tag::addClass(string $className)
Tag::removeClass(string $className)
Tag::removeAttr($attributes)
Tag::append(string $html)
Tag::prepend(string $html)
Tag::remove()
```



