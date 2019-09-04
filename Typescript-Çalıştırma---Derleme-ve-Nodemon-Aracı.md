İlk olarak NPM üzerinden Typescript compilerını kurmamız gerekiyor. Aşağıdaki **commandi ** kullanarak Typescript compilerını bilgisayarımıza yükleyebiliriz.

`npm install -g typescript`

yukarıdaki **-g parametresi** Typescript'i global olarak bilgisayarımıza kurmamızı sağlıyor. Typescript compilerını bu şekilde bilgisayarımıza kurduktan sonra alternatif geliştirme araçlarını artık kullanabiliriz.

## TypeScript’in Derlenmesi / Çalıştırılması

Komut satırında dosyanın bulunduğu dizin üzerinden aşağıdaki komut ile kod dosyanızı derleyebilirsiniz.

`tsc test.ts`

**test.ts** kod dosyanızın derlenip **test.js** olarak aynı dizine kaydedilmiştir. Bu derlenen dosyayı da çalışmak için aşağıdaki komutu yazabilirsiniz.

`node test.js`

Nodemon aracı yapilan değişikliklere otomatik reset işlemini uygularve değişiklikleri yayına yansıtır.

## Nodemon Paketinin Kurulumu

Nodemon aracını kullanabilmek için öncelikle ilgili paketin aşağıdaki kod aracılığıyla entegre edilmesi gerekmektedir.

`npm install -g nodemon`

Paket yüklemesini gerçekleştirdikten sonra sunucuda Nodemon aracını aktifleştirmemiz gerekmektedir. Normalde sunucuyu aşağıdaki kod ile yayına almaktayız.



Bu kod Nodemon aracını aktifleştirmeyecektir. Dolayısıyla aşağıdaki kod ile sunucuya açılış yaparsak ilgili aracımız aktif bir şekilde sürece dahil olacaktır.

eskiden `node test.js`   satırıyla yaptıgımız işi

`nodemon test.js` diyerek otomatik olarak **watch **edebiliriz. Her seferinde **node test.js ** komutunu çalıştırmamıza gerek kalmaz.

İşte bu şekilde sunucudaki tüm değişiklikler Nodemon aracı tarafından takip edilecek ve gerektiği taktirde sunucu resetlenip yenilikleri hali hazırda yayına sunulacaktır.
