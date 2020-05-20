# Meta Tags

### Title
> Meta::title(string $text = null)

Değer girilirse title değiştirilir, boş bırakılırsa title değerini döndürür.
Değer değiştirmek yerine ekleme yaplılmak istenirse append ve prepend kullanılabilir.
```
//Title oluşturma
Meta::title("Anasayfa");
echo Meta::title();

//Üzerine yazılabilir
Meta::title("Başka bir sayfa");
echo Meta::title();

//Başa yada sona ekleme yapılabilir.
Meta::title()->append(" | Site Adı");

//ekran çıktısı için
echo Meta::title();
```
_Html çıktısı_
```
<title>Anasayfa</title>
<title>Başka bir sayfa</title>
<title>Başka bir sayfa | Site Adı</title>
```


### Meta Tag name özelliği
> Meta::setName(string $name, string $content, string $property = null)

Adı girilen meta etiketini oluşturur daha önce oluşturulmuşsa üzerine yazar, eski meta tagi silinir
```
Meta::setName("description", "Sayfa açıklaması...");
Meta::setName("description", "Sayfa açıklaması...", "og:description");

//ekran çıktısı için
echo Meta::getNames("description");
```
_Html çıktısı_

`<meta name="description" content="Sayfa açıklaması..." property="og:description"/>`



> Meta::addName(string $name, string $content, string $property = null)

Adı girilen meta etiketini oluşturur daha önce oluşturulmuşsa aynı isimde bir etiket daha oluşturulur.
```
Meta::addName("description", "Sayfa açıklaması...");
Meta::addName("description", "Sayfa açıklaması...", "og:description");

//ekran çıktısı için
echo Meta::getNames("description");
```
_Html çıktısı_

```
<meta name="description" content="Sayfa açıklaması..."/>
<meta name="description" content="Sayfa açıklaması..." property="og:description"/>
```
