Sınıf kavramı oluşturacağımız benzer nesneleri tek bir çatıda oluşturmamıza imkan sağlar.

Örnek olarak ilk önce 2 nesne tanımlayacağım. İkisi de bir SteemIt kullanıcısı olacak.

`let scaevola = {`
    `name: "Mustafa Balcı",`

    `repLevel: 49,`

    `follower: 113,`

    `following: 110`
`}`

`let terlikvar = {`

    `name: "Mücahit Ahmet Ok",`

    `repLevel: 38,`

    `follower: 41,`

    `following: 155`

`}`

SteemIt üzerinde iki profil için birer nesne oluşturduk. Gördüğünüz ortak noktaları var.

İki nesnenin de property’leri (name, repLevel, follower, following) aynı. Peki elimizde bir “kullanıcı” taslağı olsaydı ve yeni kullanıcıları bu taslak üzerinden belirleseydik daha kolay olmaz mıydı? Tabi ki. Buna imkan sağlayan konsepte class yani sınıf diyoruz.

Class anahtar kelimesiyle bir sınıf yaratarak devam edelim.

`class SteemItUser {`

    `name: string;`

    `repLevel: number;`

    `follower: number;`

    `following: number;`

`}`

Şu anda sınıfımızı oluşturduk. Peki bu sınıfa ait nesneleri nasıl oluşturacağız? Cevap:` new anahtar kelimesi` ile.

`let scaevola = new SteemItUser;`


`scaevola.name = "Mustafa Balcı";`

`scaevola.repLevel = 49;`

`scaevola.follower = 113;`

`scaevola.following = 110;`


-------------------------------- (Ikıncı obje)


`let terslikvar = new SteemItUser;`


`terslikvar.name = "Mücahit Ahmet Ok";`

`terslikvar.repLevel = 38;`

`terslikvar.follower = 41;`

`terslikvar.following = 155;`


