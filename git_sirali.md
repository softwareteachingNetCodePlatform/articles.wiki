
echo "# DayGitHubDeneme" >> README.md

git i kurduktan sonra windows terminalden windows kullanıcı adı altında cmd açılır ve aşağıdakiler girilir

git --version
git config --global user.email "email_adresiniz"
git config --global user.name "isminiz"
git config --global color.ui true
git config --global -l (version bilgisi dışında yukarıdakileri görüntülememizi sağlar)

lokalde bir klsör oluşturduk E:\forGitGitHubLesson , klasör içindeyken, ustte adres çubuğunda yazan herşeyi silip
cmd yazıyoruz(pc nin terminal ekranına gidiyoruz), burdayken ilk yazacağımız kod :

/*burada github hesabına gidip oluşturduğumuz forGitGitHubLessonSunucu repository inin yolunu 
git clone https://github.com/softwareteachingNet/forGitGitHubLessonSunucu.git   gibi bir satırla çalıştırırsak,
E:\forGitGitHubLesson\forGitGitHubLessonSunucu şeklinde, bilgisayarımıza yani lokalimize almış oluruz
    
forGitGitHubLessonSunucu klasörü içinde ilkDosyam.txt dosyası oluşturup içine bir metin yazarız.kaydederiz.

sonra forGitGitHubLessonSunucu>git add .    ve   sonra     git commit -m"v1"    yaptıktan sonra şu mesaj çıkar :
1 file changed,1 insertion(+)
create mode 100644 ilkDosyam.txt    mesajları çıkar

staging areaya gönderdik, sonra push ile github a 

E:\forGitGitHubLesson\forGitGitHubLessonSunucu> git push
burda biraz bekledikten sonra ya şifre isteyecek ya da     Token     isteme ekranı gelecek


intellij aç bir proje aç, bu proje ismi üzerinde terminali açarak , git init yap...
ilgili proje klasör içinde .git uzantılı rapository nin tutulduğu klasör oluşur
 
git init - lokalde açtığımız klasörün remote ile ilişkilendirilmesi için çalıştırılır
	   Bu koddan sonra bizim workspace mizde .git uzantılı  klasörün de bulunduğu alandır

git branch hasan
git checkout hasan

burası workspacemiz - bileti alıp valizi verdiğimiz yer
staging area , bekleme salonu
commit area-pasaport memurundan geçerek evrakların verildiği, uçağa geçildiği alan ve  zaman
uçak hazır olunca da push komutu ile uçuluyor
push olduktan sonra staging area boşalıyor

intellij proje ortamımız working space

git status ile working space ve staging area görülür   git add . ile working space den staging e gönderilir
git commit ile de commit store a gönderilir

intellij de class lar oluşturuldu, add demeden önceki durumda working space deyiz, yazılar kırmızı
terminalde git add . yazdık---şu an stage e gönderildi....intellij de proje klasör listeleme alanında mouse ile tıklayınca
                              yeşile döndüler


// git add README.md isteğe bağlı
git status

bu kodla beraber .src .out vs. gibi klasörler staging areaya gönderilmek üzere bekletiliyor

git add .

dediğimizde klasördeki diğer tüm dosyalar commit için staging areaya gönderilmeye hazır hale geliyor

git status
git commit -m "first commit"
git log --oneline dersek ilk versiyon bilgileri görülür hash code vs.
git log uzun olanı çıkar....burdaki kodun ilk 7 hanesini alırsak aynısı hash code, kullanıcı adı ve maili de gösterir

git branch hasan
git checkout hasan    3bf229b (HEAD -> hasan, main) v1
git branch -M main    3bf229b (HEAD -> main) v1  (hasan branch ı silindi)


git branch -M main
git remote add origin https://github.com/softwareteachingNet/DayGitHubDeneme.git
git push -u origin master/main

git config user.name      kullanıcı adını görmek için


git diff --> Working space deki değişikliği terminalde tum kodları gösterir
git diff --staged --> Staging Area daki değişiklikleri gösterir
git commit -m "first commit"
git show "hashcode" --> Versiyondaki değişiklikleri gösterir
git log --oneline   - oluşturulan versiyonları görmek için

bir repo içinde birden fazla commit olabilir, en sondakine HEAD master veya main de eklenir denir

git restore .   veya git restore dosya_ad şeklinde kullanırsak  en son
                                          yazdığımız komut satırını geri alabiliriz

git restore --staged veya git restore --staged . stagi siler...


staged deki commit olmamış , bir değişikliğin hem stagini hem de workspace ini temizlemek için 
git reset --hard kullanılır ve en son commitlenmiş değişikliğe gider.



commit üzerinde gezinmek için ;  
git checkout hash .   (nokta yazmazsak tüm geri kalan versiyonlar silinir)    belirtilen hash kodlu versiyona gider, 
o versiyon öncesi gözükür, ondan sonraki versiyonların 
hiçbiri görünmez

ornek 2.versiyona gittik, burdayken git commit -m"ensonversiyon" yaparsak kullanıcı en son 2.versiyondan memnun kalmışsa
orda kalması için yeni commit yapmış olduk

en son güncel hali main(master) hash kodluda

en son commitlenen HEAD (main,master)

git reset --hard hash (geri alınmayacak şekilde hash kodlu versiyona gider, hash kodlu versiyondan sonrası silinir)
intellij yi kapatıp açarsak , silinme kalıcı olur


commit te yazılan mesajı değiştirmek için amend


intellij yi kapatmadan ctrl+z yaparsak silinen son komut satırı geri gelir.

.git uzantılı klasör silinirse , git ile yapılan çalışmalar gider

en son commit ten sonra hiçbişey yazılmazssa , git status dendiğinde working tree clean   der.

Branch 

git push kullanarak uzak repoya göndermek için, bir kez         git remote add origin https://github.com/techproed2020/Git_...
                                           yine bir kez         git push -u origin master(veya main)

sonrasındaki tüm commitlerde git push yeterli...

üstteki komutlar bir kez yazdıktan sonra , bundan sonraki commitlerimizi remote a sadece git push ile gönderebiliriz


bir kere add . yaptıktan sonra, tekrar add gerekirse add . yapmaya gerek yok , bunu yaparız       git commit -a -m "v4"

git pull   uzaktaki dosyamızı lokalimize alıp güncellemiş oluruz

Branch- dal 

Herkes kendi lokaline projeyi çeker, ordan versiyonlamalar yapar, branchini oluşturur...
team lead e push eder...team lead bakar okey verir...diğer branch lardan gelenlere de bakar onlara da okey verir, onları versiyonlar ve proje bir bütün olur

branch ler, orjinal kodların güvenliğini sağlar,
Her developer kendi bölümünden sorumlu olur
Daha hızlı geliştirme yapılır
Daha az hata oluşur
Sorunlar daha hızlı düzeltilir

oluşturulan yeni branch ile diğerleri birbirine working space ve staging area olarak eşit...
 

git merge iki branch i birbirine birleştirir....

hasan oluşturdun örneğin, main ile birleştircez


branch hasan da iken, git merge master    veya tam tersi


branch hasan dan push edip, github da sarı satırla uyarılan alana tıklyıp , pull request yapıyoruz


git branch -M main  main--> master değiştiriyor

git branch -m [isim]    branch ın ismini değiştirir

git branch -d [isim]    branch ı siler

git commit -a -m "v4"


git merge ile birleştirmezsek branch ları , conflict ler , çakışmalar çıkabilir


birkaç tane branch var, 2 tanesini ayrı yerde birleştirip, sonra bunları master ile birleştirebiliriz

github dan master branch li dosyayı yerelimize pull ediyoruz, burda kendi branchimizle hasan branch i ile değişiklikler yapıp, githuba burdan gönderiyoruz,
sebebi ana yapıyı (master branchindekileri bozmamak)

ana yapıdan kendi yerelimize pull ettik, orda çalışıyoruz , başka biri de ana makineden pull etti, işini bitirip , benden habersiz team lead e push edebiliyor mu?
edebiliyorsa ordaki gelen dosyayı team lead master branch  ile merge yaparsa , benim branchimdeki çalışmamı nasıl yürütücem? 

kendi çalışmam,ana makine üzerinden çektiğim master branch teki versiyon üzerinde bitmeden stash komutu kullanılır,  o arada ana makinede masterda güncelleme veya
başka bir branch ile merge olmuşsa bana haber verilir ve master branch taki dosyayı güncellerim. Bunu yapmak için kendi branchımdan master a geçiş yaparım(git checkout master)

 masterdayken kodda bir değişiklik yaptık ve hasan branch ına geçtik, karşıma çıkan şu olur : 
"Please commit your changes or stash them before you switch branches." 

git stash  yazdık ve karşıma :
"Saved working directory and index state WIP on main: 9563b1d C5" ilgili hash kodu ve mesajı ile kaydedildi - stash yolu ile...

git stash list yazarsam karşıma yukarıdaki hash kodu ve mesajının olduğu şu şekilde bir metin çıkar:
"stash@{0}: WIP on main: 9563b1d C5"

stash leme işleminden sonra working tree clean olur git status dersen bunu görürsün...

git checkout hasan dersem bu sefer stash istemez ve branchıma geçerim


burda git status dersek, workingspace clean der....ve merge yapabiliriz

merge yaptıktn sonra main ve hasan yanyana gelir...
git checkout main yapıp main deyken:

git stash pop    komutu ile kod satıırında yazdığım ama commitlemediğim stash lediğim satır geri gelir...

push sırasını team lead in ayarlaması lazım...

gitHub daki bir repoyu lokale indirme işlemine CLONE denir.

lokalden github a gönderme işlemine PUSH,

Fetch ve merge işleminin birlikte yapılmasına PULL denir.


boş bir klasör aç, içine gir ustte arama çubuğunda cmd yaz komut satırında ilgili klasör dizinindeyiz, burda   :
git clone [github dan klonlayacağımız repesitory nin içine gir adresi]

komutunu gir, githubdaki bu deponun tüm dosaları ile birlikte açtığımız yeni klasörün içine kopyalandığını görürüz...

yerele klonlanmış bir dosyayı intellij den çağırdığımızda , bu dosya üzerinde bir satır yazdıktan sonra, git add . , git commit -m"versname"   yaptıktan sonra
direkt olarak git push yaparak GitHub a gönderebiliriz














