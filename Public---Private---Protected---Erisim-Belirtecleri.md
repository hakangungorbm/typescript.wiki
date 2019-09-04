Access Modifiers (Erişim belirteçleri) property ve metotlar için kullanılır. Amaç class’ın içerisindeki görünürlüklerini değiştirmektir. **Default olarak metotlar ve property’ler public‘dir.** Constructor’da tanımlanan parametre
public olarak tanımlandığından ilgili parametre de public olacaktır.

Private: Private sadece tanımlandığı sınıf ve o sınıftan türetilen objeler üzerinden erişilebilir. Kalıtımla üretilen sınıflardan da erişilemez.

Protected: Hem kendi tanımlandığı sınıf içinden hemde kalıtımla üretilen sınıflar içinden erişilebilir.

Public: Heryerden erişebilir.

class Playlist {

       private songs: Song[] = [];
 
       static maxSongCount: number = 30;

       constructor(public name: string) {

      }

      addSong(song: Song) {
              if (this.songs.length >= Playlist.maxSongCount) {
                throw new Error('Playlist is full');
              }

        this.songs.push(song);
     }

}

// Creating a new instance

`var playlist = new Playlist('My Playlist');`

// Accessing a public instance property

`var name = playlist.name;`

// Calling a public instance method

`playlist.addSong(new Song('Therapy?', 'Crooked Timber'));`

// Accessing a public static property

`var maxSongs = Playlist.maxSongCount;`

Burada dikkat edileceği gibi metotlar functionlar gibi tanımlanmıştır, yani **function keyword’u** eksiktir.

Metotları **statik **yapmak için metot önüne **static keyword**’ü eklenilir. **Statik öğeler class’a ait herhangi**
**bir instance olmasa bile çağrılabilir. **
