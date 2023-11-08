commit = projenin o anki halini kaydetme
undo = tüm değişiklikleri geri al
diff = 2 commit arasındaki farkları görmek için kimin yaptığını görmek için
branching = projenin paralel versiyonlar denemek için bi yandan mysql bi yandan postgresql ile sürdürürken gibi
merging = branchingle aynı sanırım 

									Visual Studio Code

**discard changes = commit etmediğimiz tüm değişiklikleri siler.

**undo last commit = son commit geri alınır. stage olarak kalır kodları durur yani ama commitliği gider bidaha commite basarsan her şey olduğu gibi aynıya döner.

**revert == o committeki işlemleri siliyor işlemler uçuyor gidiyor.

**commint amend = diyelimki commit3 diye commitledin. başka değişiklikler yapıp commit dediğinde 
commit4 olcak ama commint amend ile commit3 üzerine ekleyebiliyoruz sanki commend3 de yapmış gibi.

**Stash = değişiklikleri rafa kaldırıyor
**PopStash = değişiklikleri geri alıyoruz
**Stash(Include Untracked)= stage olmayan dosyaları da atar(örn yeni componen oluşturduk bu şekilde atmamız gerek yoksa onu stash'e almaz)

**Ignore = git ile işi olmayan dosyaları belirlememizi sağlıyor (.gitignore sayfası açıp örn test.html yazınca test.html kalkıyor) (*.css  css olan dosyaları kaldırır)

									Terminal
		Kodlar Terminale (kurulum ve güncelleme) init,add,commit
1.giti açıyor

git init

2.stage yapıyor

git add .

3.commitliyoruz -m den sonra yazdığımız mesajımız

git commit -m "initial commit"

2. kodda değişiklik yaptı 2 ve 3 adım yeniden

git add .

3.

git commit -m "commit1"


veya 2. 3. adım tek adıma düşürülebiliyor. hem add hem commit

git commit -am "commit1"



		Kodlar Terminale (durumlar nedir diye kontrol etmek için) status,log,show

git status		commit edilmemiş yeni güncellenmiş dosyaları gösterir


git log	--pretty=oneline	koduyla commitleri görüyoruz

git show 2d33b0a4       kodunu verdiğimiz commitin içeriğini gösteriyor.



		Kodlar Terminale (silme taşıma) checkout,reset,reset --hard


git checkout Home.jsx		staged alanına eklenmemiş dosya değişikliğini geri alır(discard changes gibi)

git reset Home.jsx		staged area ya eklenmiş dosyayı geri çıkartmamızı sağlıyor stage den geri çıkıyor

git reset --hard		son commit haline geri getiriyor aslında stage alanındaki dosyaları geri alıyor(discard changes gibi) ardından resetle siler gibi siliyor 2 iş tek seferde.


		Kodlar Terminale(branch işleri) branch,merge

git branch birincibranchim            birinci branch i oluşturdum

git branch ikincibranchim

git branch         baktım hangi branclerim var

git checkout birincibranchim      birinci branch e geçiş yaptı

git merge ikincibranchim          ikincibranchimi birinci brachime merge ettim(içinde bulunulan branche ismi verilen branch merge edilir)

git branch -d ikincibranchim       ikincibranchimi sildim


		Kodlar Terminale(stash) stash

git stash save -a "birincistashim"           birinci stash i oluşturdum

git stash list			baktım hangi stashlerim var

git stash apply "stash@{0}"     stash0 ı çeker yani en sonki stashleneni ve apply sayesinde stash silinmez    	

git stash pop "stash@{0}" 	stash0 ı çeker yani en sonki stashleneni ve pop yüzünden stash silinir

git stash drop "stash@{1}"      stash1 i sildim direkmen.         



								Visual Studio
Undo = discard changes ile aynı şeydir(projeye sağ tık sonra undo) son commite döner özellikler

wiew history => sağ tık reset => keep changes  = bu şekilde sağ tık yaptığımız commite döneriz ama şuan ki özellikleride tut deriz

wiew history => sağ tık reset => delete changes = bu şekilde sağ tık yaptığımız commite döneriz ama şuan ki özellikleride tutmayız. direk o commit zamanı ne varsa o







