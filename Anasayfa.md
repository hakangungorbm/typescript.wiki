Typescript Microsoft tarafından üretilmiş Apache 2.0 Lisansı altında yayınlanmış açık kaynak kodlu bir dildir. Javascript ile yazılmış kodları daha iyi bir şekilde yönetimini sağlar.

Typescript javascriptin süperset’i olarak tanımlanır. Bu da javascript’in tüm özelliklerine ek olarak, kullanışlı özelliklerin eklendiği anlamına gelir. Kendi dilini javascript kodlarına çevirir. Javascript olduğu için hemen hemen her makinede çalışabilir.

TS sayesinde değişkenlere, parametrelere ve fonksiyonlara tip atanabilmektedir. Bu opsiyonel olmakla beraber,projede bugları önlemekte ve gelecekte sorunların yaşanması durumlarını engellemektedir. Ayrıca kod daha okunaklı olmaktadır.
Kullanılabilecek tipler;
* String
* Number
* Boolean
* Array
* Any
* Void
* Null
* Tuple
* Enum
* Generics

Typescriptin javascript ile yakın ilişkisinden dolayı javascript ile yazılmış sayısız kütüphane ile çalışabilinir.
Angular,Ember, Backbone, Durandal, jQuery, Knockout, Modernizr, PhoneGap, Prorotype, Raphael, Underscore...

Javascript ile karşılaşılan genel problemler aşağıdaki gibidir:

* Prototypal inheritance
* Equality and type juggling
* Management of modules
* Scope
* Lack of types

## Prototypal Inheritance

 Prototype temellli programlama zor olduğu için typescript bunu class,module ve interface ekleyerek çözmüştür.

## Management of Modules

Diğer dosyalar ve komponentler import edilebilir

Javascriptle çalışırken karşımıza gelen muhtemel problemler aşağıdaki gibi olabilir

* web sayfasına scripti eklemeyi unutmak
* scriptleri sayfaya yanlış sırada eklemek
* kullanılmayacak olan scripti fazladan eklemek

Bununla birlikte javascript dosyalarını minimize(minify) etmek için aşağıdaki problemlerle karşılaşabiliriz

* scriptleri birleştirirken yanlış sırada birleştirme
* tek satırlık yorumları çözümleyemeyen tool’lar
* birleştirilmiş ve minimize edilmiş kodları debug etme

## Tooling

Typescript’in getirdiği:

* **intellisense** (Otomatik kod tamamlama ve kod yardimcisi)
* **navigation** (tarayicinin bircok ozelligini kullanma)
* **refactoring** (kodun işlevselliğini değiştirmeden, kodun kalitesinin artırılması süreci)

gibi özellikler de öne çıkmasında yardımcıdır. Büyük projeler için dizayn edilen Typescript bu toollar ile işleri kolaylaştırır.

## Scope

C gibi dillerde süslü parantezler yeni bir context oluşturmak için kullanılır. Ancak javascriptte süslü parantez içerisinde tanımlanan bir değişkene dışardan erişmek mümkündür. Bunun için javascriptte let keyword’u kullanılır. Var yerine bu keyword ile tanımlanan değişken sadece scope içerinde düzenlenebilir olacaktır.

Typescript scope sorunlarını derlemeden önce uyararak bizlere bildirir.

## Lack of Types

Javascriptin bir diğer sorunu ise tiplerdir. Bir değişkene bir değeri atadıkdan sonra başka tipteki bir değeri atayabilirsiniz. String olarak atanmış bir değişkeni integer’a ,objeye hatta metoda bile atayabilirsiniz.

Javascript is valid typescript

Birkaç istisna dışında tüm javascript typescriptte geçerlidir. Javascript kodunuzu typescript dosyanın içerisine ekleyebilirsiniz. Ancak type script içerisinde geeçerli kod ile error-free kod arasında ince bir farklılık vardır, typescript kendisine uyuşmayan kısımlarda kullanıcıyı uyararak bilgilendirecektir.

Transfer edilen tüm javascript kodları geçerli bile olsa kullanıcıya hata veya uyarı şeklinde bilgilendirme gelebilir. Genel olarak bu sorun javascriptin dinamik tipte olmasından kaynaklıdır eğer bir değişkene atama yapıldıktan sonra başka bir tipe atama yapılırsa hata verecektir, ancak kodu derleyecektir.
