Her Object-Oriented Programming(OOP) yaklaşımını benimseyen programlama dilinde olduğu gibi sınıf elemanlarından **get** ve **set** propertyleri TypeScript dilinde de mevcuttur.

İşlevsel açıdan dışardan gelecek veriyi karşılayacak olan **“set”** ve dışarıya veri gönderecek **“get”** olmak üzere iki tipi mevcuttur.

TypeScript’te get ya da set property’si oluşturabilmek için fonksiyon yapılarından faydalanılmaktadır. Hangi tipte property tanımlanacaksa fonksiyon başına **“get” ya da “set”** keywordlerinin belirtilmesi yeterlidir.

Bu bilgiler eşliğinde aşağıdaki örnek tanımlamayı inceleyiniz.

export class ExampleMember {

    private _x: string;

    public get xGet() {

        return this._x;  /

    }

    public set xSet(text: string) {

        this._x = text;

    }
}


Şimdide kullanalım:

export class AppComponent {
  constructor() {

    let instance: ExampleMember = new ExampleMember();

    instance.xSet = "Hello";

    alert(instance.xGet)

  }

}

