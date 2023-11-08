********************************* vite kurulum
npm create vite@latest
cd projename
npm i
npm run dev


*********************************** state aktarımı
childdan parente method oluşturup gönderiyorduk
parentten childe direk hangi değeri gönderceksek gönderiyorduk


********************* normal kurulum
npx create-react-app projename
cd projename
npm start


************************Json server oluşturup localde kullanma
json-server -npm sitesinde

getting started altında

npm install -g json-server

ardından

alternative port altında

json-server --watch api/db.json --port 3004


*******************************React icon
npm install react-icons --save



******************************React Router
terminale indirme npm install react-router-dom
daha sonra main.jsx'e  import {BrowserRouter} from 'react-router-dom'

browser router ile projeyi kaplama     
<BrowserRouter>
    <App />
</BrowserRouter>

daha sonra kullandığımız component içine import {Routes,Route,Link} from 'react-router-dom'

daha sonra Div App içinde böyle kodladık element açılacak component

    <nav>
        <Link to="/">Home</Link>
        <Link to="/aboutUs">About</Link>
    </nav>

      <Routes>
        <Route path="" element={<Home />} />
        <Route path="/aboutUs" element={<AboutUs />} />
      </Routes>

//Navlink linkten farkı hangi linkteysen aktif olduğunu belli ediyor o sayede bastığınız link butonuna css uygulayabilirsin rengi değişir aktif olanın
//bunu da nav a.active{} diye açıp css de yazabiliriz

//link kullanmak istemiyoruz mesela buttona basıp başka bir path'e(linke yani adrese) gitmek istiyoruz useNavigate kullanıyoruz
//veya button ile bir başka linke gitmek istiyorsak
<Link to='/menu'> <button>Order</button> </Link>
// <Route path="*" element=<WrongPath />}></Route> diyip kodlayarak hiç olmayan path e gidenler için hata componentine yönlendirebiliyoruz

// İç içe routeler aşağıdaki gibi route ler iç içe olacak ve / kullanılmayacak. + history componentinde Outlet tanımlanacak
        <Route path="/history" element={<History />}>
          <Route path="company" element={<Company />}/>
          <Route path="team" element={<Team />}/>
        </Route>
// diyelim ki sayfaya geldik sonra her öğrencide farklı olan bir linke gideceğim öğrenci/2 yani 2 id li öğrencinin görebileceği ekran açılacaksa
        <Route path="/members" element={<Members />}></Route>
        <Route path="/members/:memberId" element={<MemberDetail />}></Route> //biçiminde kodluyor membedId değerini API den veya DB den alıp getiriyoruz.

// öğrenci/2 ye gittik daha sonra 2 id ye göre ekranda bir şeyler göstercem 2 id sini // aşağıdaki kodla alıyoruz memberID=2 olarak çekmiş oluyoruz 1 satırcık kod ile sonra ekrana yazdım.

    const {memberId} = useParams();
    MemberDetail {memberId};

//useSearchParams ile id ye göre filtreleme çekme işlemleri yapıyoruz. aşağıdaki kodda üstekinde aktif alttakinde tüm öğrencileri gör kodları 
    const[searchParams,  setSearchParams] = useSearchParams()
  return (
    <>
      <div>Members</div>
      <button onClick={() => setSearchParams({filter: 'active'})}>Aktif Üyeler</button> //sadece aktif öğrenciler

      <button onClick={() => setSearchParams()}>Tüm Üyeler</button> //tüm öğrenciler
    </>
  )

*********************************************formik
npm install formik --save












## # 