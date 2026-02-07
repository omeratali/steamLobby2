

steamLobby projesi, Unreal Engine kullanılarak geliştirilmiş, Steam altyapısı üzerinden çalışan multiplayer lobby odaklı bir teknik demo projesidir.

Bu proje, Unreal Engine’de online session yönetimi, Steam entegrasyonu ve multiplayer temel akışlarını öğrenmek ve sergilemek amacıyla hazırlanmıştır.

Proje Hakkında

* Proje multiplayer lobby mantığını temel alan bir teknik demodur.
* Steam üzerinden oturum oluşturma ve katılma sistemlerini test etmeye odaklanır.
* Geliştirme süreci portföy ve öğrenme amaçlıdır.
* Sistemler ölçeklenebilir ve farklı multiplayer projelere temel oluşturacak yapıdadır.

 Öne Çıkan Özellikler

* Steam tabanlı multiplayer session yapısı.
* Lobby oluşturma ve lobby’ye katılma akışı.
* Online Subsystem (Steam) entegrasyonu.
* Blueprint ve C++ birlikte kullanılan yapı.
* Unreal Engine multiplayer mimarisine uygun proje düzeni.

Multiplayer ve Steam Entegrasyonu

* Proje, Unreal Engine için Advanced Sessions Plugin kullanılarak geliştirilmiştir.
* Steam üzerinden session oluşturma, arama ve katılma işlemleri bu plugin aracılığıyla yönetilmiştir.
* Geliştirme ve test sürecinde geçici Steam App ID (SteamDevAppId) kullanılmıştır.
* Online testler yerel ağ ve Steam arkadaş bağlantıları üzerinden gerçekleştirilmiştir.
* Steam entegrasyonu demo ve portföy amaçlı olarak yapılandırılmıştır.
* Proje, Steam altyapısı üzerinde temel multiplayer mantığını göstermeyi hedefler.

Kullanılan Sistemler

 Session ve Lobby Sistemi
* Create Session (Oturum Oluşturma).
* Find Session (Oturum Arama).
* Join Session (Oturuma Katılma).
* Session state kontrolü.
* Lobby üzerinden oyuncu yönetimi.

 Kurulum ve Test

Projeyi test etmek için aşağıdaki adımları izleyebilirsiniz:

1. Repoyu bilgisayarınıza klonlayın.
2. Projeyi Unreal Engine ile açın (Gerekli pluginlerin aktif olduğundan emin olun).
3. Test etmeden önce arka planda Steam uygulamasının açık olduğundan emin olun (SteamDevAppId kullanımı için gereklidir).
4. Editör üzerinden veya Standalone modda "Play" diyerek lobby sistemini test edebilirsiniz.

---
Geliştirici: Ömer Atalı
