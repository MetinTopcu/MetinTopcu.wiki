Components
sayfayı parçalara ayırıyoruz her biri component

Props
property ler componentlerde bulunan değişken vs her şey.

States
bildiğimiz state ler

Lifecycle
useEffect öğrendik. useEffect sayfa açıldığında işleme başlar
unmount öğrendik, setInterval(() =>{ //her saniye number 1 artar component mount edildiğinde
setNumber(number) =>{
number+1}},1000)

return () => clearInterval(interval) //kodu ile component unmount olduğunda 1 er 1 er arttırma da duruyor yoksa unmount olsada arttırma devam ediyor sıkıntı.

Contacts App
Güzel bir uygulama geliştirdik useState, useEffect, filter ağırlıklı.

Stillendirme Temelleri
Module css diye bir şey var css dosyasının ismi örneğin syles.module.css olunca aynı sınıfa ait css ler çakışmıyor.

Fetching
Fetch sayesinde api den veri çekiyoruz
Axios sayesinde api den veri çekiyoruz. fetch den farkı Json() komutunu kullanmamıza gerek kalmıyor.
import axios from "axios";

Routing
Routing sayesinde sayfa yenilemeden sayfada bulunan şeyler değişebiliyor androiddeki fragment gibi.

Formik ile Form Yönetimi
formik sayesinde useState tanımlayıp useEffect vs bi ton uğraşmıyor form işlerini kolaylıkla yapıyoruz.
useFormik sayesinde formik return içerisinde tanımlanıyordu useFormik ile ondanda kurtuluyoruz.
npm add yup ile cmd ekliyoruz ve validation işlemleri için kullanıyoruz.

Memoization
1.video -React.memo bu kod sayesinde sayfada değişiklik olmadığında component imiz yenilenmiyor 
2.video -useMemo(value dönüyoruz) bu kod sayesinde object tanımlasakta component imiz yenilenmiyor (object her seferinde tanımlanınca başka yerde tutuluyor istisnası vardı)
3.video -useCallback(function dönüyoruz) bu kod sayesinde diyelim butonu bastıkça sayıyı 1 arttırıyoruz ama bunu başka bir component içerisinde yaparsak yeniden rendered oluyordu. bu kod sayesinde olmuyor.

Context API
Global state yönetmemizi sağlar. useState istediğimiz her componentten ulaşıp değiştirebilmemizi sağladı ve sayfayı yenileyince değişiklikler kalıcı oluyor(localStroga) kullanarak.

Realtime
socket io ile çalıştık

chatapp
redis ile gerçek zamanlı chat

localization
dil tanımları english, french, turkish

testing
test yaptık

publish
npmjs sayfasında antd
npx create-react-library



deploying
yarn global add surge

E-Commerce App





