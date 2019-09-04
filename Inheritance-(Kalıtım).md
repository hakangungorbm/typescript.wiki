OOP programlamada inheritance (miras) kavramı vardir. Typescript tede kullanabiliriz. 

Kalitim "extends" anahtar kelimesiyle yapilir. Ornek:

`class Kisi {`
    `kaydet () {`
        `console.log("Kisi Kaydedildi");`
    `}`
`}`

`//Musteriyi Kisiden miras aldik`
`class Musteri extends Kisi {`
    `satisyap () {`
        `console.log("Satis Yapildi");`
    `}`

`}`

`class Personel extends Kisi {`
    `maasOdendi () {`
        `console.log("Maas Odendi");`
    `}`

`}`

`//Musteri olusturuyorum`

`let musteri = new Musteri();`
`musteri.kaydet();  // Kisi sinifinda olmasina ragmen Musteri sinifinin obje sinde kullanabiliyorum.`
`musteri.satisyap();`



Daha Detayli bir ornek:


`class Polygon {`

 `height: number;`

      `constructor(height: number) {`

       `this.height = height;`

      `}`

     `computeArea(): number {`

       `return 0;`

      `}`

`}`


`class Triangle extends Polygon {`

 `base: number;`

       `constructor(height: number, base: number) {`

           `super(height);//bu metot çağrılmak zorundadır aksi halde hata verecektir.`

           `this.base = base;`

       `}`
 
    `computeArea() {`

       `return 5 * this.base * this.height;`

     `}`
`}`


`class Rectangle extends Polygon {`

 `width: number;`

           `constructor(height: number, width: number) {`

           `super(height);`

           `this.width = width;`

          `}`


     `computeArea() {`

           `return this.height * this.width;`

       `}`
`}`



`class Square extends Rectangle {`
               `constructor(lenght: number) {`

                     `super(length, length);`

               `}`
`}`
