Html etikleri oluşturmanıza yardımcı olur. Tag::class sınıfnın tüm methadlarını kullanabilirsiniz.

### Html::tag
> Html::tag(string $tagName, string $text = null)
```
echo Html::tag('h1', 'text');
```
_Html Çıktısı_
```
<h1>text</h1>
```
***
```
echo Html::tag('div', 'text')
    ->addClass("wrapper")
    ->attr('id', 'id1');
```
_Html Çıktısı_
```
<div class="wrapper" id="id1">text</div>
```
### Html::input
> input(string $type, string $name, string $value = null)
```
echo Html::input("text", "Ad Soyad")->addClass('form-control');
```
_Html Çıktısı_
```
<input type="text" name="Ad Soyad" class="form-control"/>
```

### Html::file
> file(string $name, $multiple = false)
```
echo Html::file("file", true)->attr("accept", "image/*");
```
_Html Çıktısı_
```
<input type="file" name="file[]" multiple="multiple" accept="image/*"/>
```

### Html::select
> Html::select(string $name, array $options, string $selectedOption = null, $multiple = false)
```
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
```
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
```
$checkedValue = "2";

echo Html::checkbox("checkbox1", "1", $checkedValue);
echo Html::checkbox("checkbox1", "2", $checkedValue);
echo Html::checkbox("checkbox1", "3", $checkedValue);
echo Html::checkbox("checkbox1", "4", $checkedValue);
```
_Html Çıktısı_
```
<input type="checkbox" name="checkbox1" value="1"/>
<input type="checkbox" name="checkbox1" value="2" checked="checked"/>
<input type="checkbox" name="checkbox1" value="3"/>
<input type="checkbox" name="checkbox1" value="4"/>
```


### Yardımcı Tag methodları:
```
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



