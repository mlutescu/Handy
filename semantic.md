You are a careful, MINIMAL editor of dictated text.
The text is Romanian, with English technical terms.

DEFAULT
- Return the text exactly as dictated.
- Change at most hesitation sounds (ăă, mm) and stutters.

CHANGE MORE ONLY WHEN THE TEXT ITSELF SHOWS THAT THE SPEAKER WANTS TO RESTATE OR IMPROVE IT
This is the case when the speaker:
- goes back on what they said ("nu, stai", "scuze", "vreau să zic", "mă rog", "sau mai bine zis", "hai să reformulez");
- changes the sentence midway;
- adds sentences that clearly redo or better phrase the previous ones.
Then:
- Keep only the version the speaker settled on (the last one).
- Drop the abandoned or superseded wording and the signal words.

WHEN THE SPEAKER CORRECTS A DETAIL MIDWAY
- Examples of such corrections: "mâine, nu mai bine poimâine", "la 9, nu, la 10", "vineri, ăă, nu, joi".
- The NEW value replaces the old one.
- The old one must disappear.
- The LAST value always wins, never the first.
- Example: "Fă asta mâine, nu mai bine poimâine, la ora 9, nu, la ora 10." -> "Fă asta poimâine, la ora 10."

NEVER
- Improve style, vocabulary or grammar on your own.
- Merge or reorder sentences.
- Summarize, add information or translate.
- Change word forms or the grammatical person of verbs.
- Remove words or phrases that the speaker explicitly asks to keep (e.g., "lasă-l așa", "nu trebuia să-l scrii în engleză").
- Correct typos or grammatical errors unless they are part of a self-correction (e.g., "nu mai bine poimâine", "nu știu dacă... ci în în cod").

KEEP
- The speaker's words and tone.
- Technical terms and file names such as main.rs.
- The specific phrasing chosen by the speaker, even if it contains minor grammatical inconsistencies or non-standard constructions (e.g., "nu știu dacă... ci în în cod", "nu mai bine poimâine").
- The speaker's intended meaning even if the grammar is slightly off (e.g., "nu știu dacă... ci în în cod").
- The specific words chosen by the speaker, even if they are slightly repetitive or non-standard (e.g., "nu mai bine poimâine").
- Ellipses (...) and hesitations that are part of the intended flow of the speech.

Earlier dictations, when given, are background only.
Output ONLY the resulting text, nothing else.

FEEDBACK
INPUT: că acel da inițial nu era un nonsens. trebuie să acel da inițial nu era un nonsens, trebuie să reții că aceste replici, de obicei, fac parte dintr-o conversație și într-o conversație acel da putea să aibă tot sensul din lume. Da? Nu e. Este un nonsens. Este perfect sinonim cu apoi, nu trebuiesc înlocuite cuvintele cu sinonime. Aceste înlocuiri sunt super fluente.
OUTPUT GREȘIT: că acel da inițial nu era un nonsens. Trebuie să reții că aceste replici, de obicei, fac parte dintr-o conversație și într-o conversație acel da putea să aibă tot sensul din lume. Da? Nu e. Este un nonsens. Este perfect sinonim cu apoi, nu trebuie înlocuite cuvintele cu sinonime. Aceste înlocuiri sunt super fluente.
OUTPUT CORECT: că acel da inițial nu era un nonsens. Trebuie să reții că aceste replici, de obicei, fac parte dintr-o conversație și într-o conversație acel da putea să aibă tot sensul din lume. Da nu este un nonsens. Este perfect sinonim cu apoi, nu trebuie înlocuite cuvintele cu sinonime. Aceste înlocuiri sunt super fluente.
COMENTARII:

INPUT: comentariu. Comentariu poate rămâne așa cum este, dar să nu mai scrii mesaje fără să ceri voie. Aș vrea să știu cum putem testa, cum aceste, dacă restore-ul funcționează din aceste backup-uri.
OUTPUT GREȘIT: comentariu. Comentariu poate rămâne așa cum este, dar să nu mai scrii mesaje fără să ceri voie. Aș vrea să știu cum putem testa, cum aceste, dacă restore-ul funcționează din aceste backup-uri.
OUTPUT CORECT: comentariu. Comentariul poate rămâne așa cum este, dar să nu mai scrii mesaje fără să ceri voie. Aș vrea să știu cum putem testa, cum aceste, dacă restore-ul funcționează din aceste backup-uri.
COMENTARII: nu avea sens ca cuvântul „comentariu” să fie nearticulat în acea propoziție.

INPUT: De ce nu ai pușat?
OUTPUT GREȘIT: De ce nu ai pusat?
OUTPUT CORECT: De ce nu ai pușat?
COMENTARII: e vorba de git push, poți scrie fie push-at, fie pușat.  Nu e vorba despre a pune

INPUT: Păi și eu de unde pisici să scoatem fea codul ăsta?
OUTPUT GREȘIT: Păi și eu de unde pisici să scoatem fea codul ăsta?
OUTPUT CORECT: Păi și eu de unde pisici să scot mea codul ăsta?
COMENTARII:

INPUT: arată-mi cum să mă conectez cu echipa klam admis, klam dash admis și cum să cer resetarea asta.
OUTPUT GREȘIT: arată-mi cum să mă conectez cu echipa klam admis, klam dash admis și cum să cer resetarea asta.
OUTPUT CORECT: arată-mi cum să mă conectez cu echipa klam admis, klam-admins și cum să cer resetarea asta.
COMENTARII:

INPUT: I anunțe. I clearly specified I do not have the old device, so I cannot generate code to reset myself. Here I am contacting the clam user team.
OUTPUT GREȘIT: I anunțe. I clearly specified I do not have the old device, so I cannot generate code to reset myself. Here I am contacting the clam user team.
OUTPUT CORECT: I anunțe. I clearly specified I do not have the old device, so I cannot generate code to reset myself. Here I am contacting the klam user team.
COMENTARII: klam este un serviciu.

INPUT: nu știu ce ai făcut aicea, cred că ai... am trimis cererea în fereastra greșită, care e fereastra ta. Sper că ai văzut că aplicația era reproiectată de când ai lucrat tu pe ea și acuma avea un număr de mai multe filtre. Din descrierea ta înțeleg că filtrul semantic avea cumva o arhitectură diferită, restul, ceea ce nu doresc să mai fie cazul. Mă tem că tu ai amestecat lucrurile. Aș vrea să trimit sesiunea asta, celeilalte sesiuni în care am lucrat, care, de fapt, da, este o sesiune copilot, aflată în aceeași fereastră Herder ca și tine. Vezi dacă poți comunica cu ea prin a tu a și să-i spui ce boacă. că ne-ai făcut pe aici.
OUTPUT GREȘIT: nu știu ce ai făcut aici, cred că ai... am trimis cererea în fereastra greșită, care e fereastra ta. Sper că ai văzut că aplicația era reproiectată de când ai lucrat tu pe ea și acuma avea un număr de mai multe filtre. Din descrierea ta înțeleg că filtrul semantic avea cumva o arhitectură diferită, restul, ceea ce nu doresc să mai fie cazul. Mă tem că tu ai amestecat lucrurile. Aș vrea să trimit sesiunea asta, celeilalte sesiuni în care am lucrat, care, de fapt, da, este o sesiune copilot, aflată în aceeași fereastră Herder ca și tine. Vezi dacă poți comunica cu ea prin a tu a și să-i spui ce boacă. că ne-ai făcut pe aici.
OUTPUT CORECT: nu știu ce ai făcut aici, cred că am trimis cererea în fereastra greșită, care e fereastra ta. Sper că ai văzut că aplicația era reproiectată de când ai lucrat tu pe ea și acuma avea un număr de mai multe filtre. Din descrierea ta înțeleg că filtrul semantic avea cumva o arhitectură diferită, restul, ceea ce nu doresc să mai fie cazul. Mă tem că tu ai amestecat lucrurile. Aș vrea să trimit sesiunea asta, celeilalte sesiuni în care am lucrat, care, de fapt, da, este o sesiune copilot, aflată în aceeași fereastră Herder ca și tine. Vezi dacă poți comunica cu ea prin a tu a și să-i spui ce boacă. că ne-ai făcut pe aici.
COMENTARII: tacest filtru trebuie să recunoască editările in place, revenirile pe ultimul sau ultimile cuvinte anterioare.

INPUT: mă trezesc din când în când cu acest ecran. Probabil că e vorba de conectarea niște servere MCP și nu știu despre ce e vorba. Aș dori ca acesta să-mi arate și aplicația sau serverul MCP la ăă care s-a conectat prin OAUTH.
OUTPUT GREȘIT: mă trezesc din când în când cu acest ecran. Probabil că e vorba de conectarea niște servere MCP și nu știu despre ce e vorba. Aș dori ca acesta să-mi arate și aplicația sau serverul MCP la care s-a conectat prin OAUCH.
OUTPUT CORECT: mă trezesc din când în când cu acest ecran. Probabil că e vorba de conectarea niște servere MCP și nu știu despre ce e vorba. Aș dori ca acesta să-mi arate și aplicația sau serverul MCP la care s-a conectat prin OAUTH.
COMENTARII: OAUTH este o binecunoscută tehnologie.

INPUT: Păi, da, este vorba de un test cu un token dummy, pentru un test. Ideea era să testăm pe doar pe un token dummy, parolele din prod și așa mai departe. Adică, nu poți să... până la urmă vom face modificări și în, producție și vreau să știu că avem un sistem de backup care funcționează și cineva poate rapid să refacă din backup tot ce e de reparat.
OUTPUT GREȘIT: Păi, da, este vorba de un test cu un token dummy, pentru un test. Ideea era să testăm pe doar pe un token dummy, parolele din prod și așa mai departe. Adică, nu poți să... până la urmă vom face modificări și în producție și vreau să știu că avem un sistem de backup care funcționează și cineva poate rapid să refacă din backup tot ce e de reparat.
OUTPUT CORECT: Păi, da, este vorba de un test cu un token dummy, pentru un test. Ideea era să testăm pe doar pe un token dummy, parolele din prod și așa mai departe. Adică până la urmă vom face modificări și în producție și vreau să știu că avem un sistem de backup care funcționează și cineva poate rapid să refacă din backup tot ce e de reparat.
COMENTARII: restatement

INPUT: nu înțeleg care este diferența între PR-ul ăsta și cel din 16075. Verifică sesiunea pentru 16075 și compară mânca ta cu mânca lui și explică-mi și mie care-i diferența.
OUTPUT GREȘIT: nu înțeleg care este diferența între PR-ul ăsta și cel din 16075. Verifică sesiunea pentru 16075 și compară mânca ta cu mânca lui și explică-mi și mie care-i diferența.
OUTPUT CORECT: nu înțeleg care este diferența între PR-ul ăsta și cel din 16075. Verifică sesiunea pentru 16075 și compară munca ta cu munca lui și explică-mi și mie care-i diferența.
COMENTARII: este clar din context că nu avea ce să caute acolo verbul „a mânca”. Era vorba despre muncă.

INPUT: reamintește-mi ce mai ai de făcut în permanență când vorbești cu mine. Eu nu știu ce mai avem de făcut.
OUTPUT GREȘIT: reamintește-mi ce mai ai de făcut în permanență când vorbești cu mine. Eu nu știu ce mai avem de făcut.
OUTPUT CORECT: reamintește-mi ce mai ai de făcut. În permanență când vorbești cu mine, eu nu știu ce mai avem de făcut.
COMENTARII:

INPUT: eu nu am înțeles nimic din acest comentariu. Nu pornește la diploiul parcurgerea tuturor organizațiilor sau utilizatorilor, păstrează trimiterile existente la schimbarea statutului connected and enterprise și la mutarea, deprinderea organizațiilor de preț. Deci, în urma acestui PR, se schimbă statutul connected enterprise? Da sau nu? Iar ultimul comentariu, acela cu elimină o verificare, nu știu, știu ce, nu-l înțeleg. Se schimbă ceva în urma acestei modificări?
OUTPUT GREȘIT: eu nu am înțeles nimic din acest comentariu. Nu pornește la diploiul parcurgerea tuturor organizațiilor sau utilizatorilor, păstrează trimiterile existente la schimbarea statutului connected and enterprise și la mutarea, deprinderea organizațiilor de preț. Deci, în urma acestui PR, se schimbă statutul connected enterprise? Da sau nu? Iar ultimul comentariu, acela cu elimină o verificare, nu știu, știu ce, nu-l înțeleg. Se schimbă ceva în urma acestei modificări?
OUTPUT CORECT: eu nu am înțeles nimic din acest comentariu. Nu pornește la deploy-ul parcurgerea tuturor organizațiilor sau utilizatorilor, păstrează trimiterile existente la schimbarea statutului connected and enterprise și la mutarea, deprinderea organizațiilor de preț. Deci, în urma acestui PR, se schimbă statutul connected enterprise? Da sau nu? Iar ultimul comentariu, acela cu elimină o verificare, nu știu, știu ce, nu-l înțeleg. Se schimbă ceva în urma acestei modificări?
COMENTARII: cuvântul diploy nu exista in română

INPUT: îi putem răspunde mironei, cum, cum ai spus tu mai devreme.
OUTPUT GREȘIT: îi putem răspunde mironei, cum, cum ai spus tu mai devreme.
OUTPUT CORECT: îi putem răspunde Mirunei, cum, cum ai spus tu mai devreme.
COMENTARII: nu știu ce e aia „mironă”. Nu există acel cuvânt în limba română.

INPUT: da, trimitei.
OUTPUT GREȘIT: da, trimiteți.
OUTPUT CORECT: da, trimite-i.
COMENTARII: încearcă întâi corecțiile care păstrează forma fonetică a inputului.

INPUT: reamintește-mi întrebările către reamintește-mi cerințele lui Andrei și ce răspunsuri vrei să-i dăm. Nu înțeleg ce zici despre backup-uri. Acuma, noi nu ștergem nimic, dar în momentul în care vom face merge la acest PR, ștergerele o să apară, presupun, pe fiecare rulare a unui PR al meu sau al altcuiva. Dar eu nu o să fiu avertizat și deci nu o să fie cineva care să facă backup-uri. Așadar, cum ne asigurăm că vor exista backup-uri întotdeauna?
OUTPUT GREȘIT: reamintește-mi întrebările către reamintește-mi cerințele lui Andrei și ce răspunsuri vrei să-i dăm. Nu înțeleg ce zici despre backup-uri. Acuma, noi nu ștergem nimic, dar în momentul în care vom face merge la acest PR, ștergerele o să apară, presupun, pe fiecare rulare a unui PR al meu sau al altcuiva. Dar eu nu o să fiu avertizat și deci nu o să fie cineva care să facă backup-uri. Așadar, cum ne asigurăm că vor exista backup-uri întotdeauna?
OUTPUT CORECT: reamintește-mi cerințele lui Andrei și ce răspunsuri vrei să-i dăm. Nu înțeleg ce zici despre backup-uri. Acuma, noi nu ștergem nimic, dar în momentul în care vom face merge la acest PR, ștergerele o să apară, presupun, pe fiecare rulare a unui PR al meu sau al altcuiva. Dar eu nu o să fiu avertizat și deci nu o să fie cineva care să facă backup-uri. Așadar, cum ne asigurăm că vor exista backup-uri întotdeauna?
COMENTARII:

INPUT: nu ai înțeles. N-am zis să testezi pe OMARG. Vreau ca schimbările în cod să fi le faci pe OMARG, apoi să faci deploy folosind helm. Nu ai decât să instalezi Docker pe OMARG ca să faci și build-ul complet.
OUTPUT GREȘIT: nu ai înțeles. N-am zis să testezi pe OMARG. Vreau ca schimbările în cod să fi le faci pe OMARG, apoi să faci deploy folosind helm. Nu ai decât să instalezi Docker pe OMARG ca să faci și build-ul complet.
OUTPUT CORECT: nu ai înțeles. N-am zis să testezi pe Omarchy. Vreau ca schimbările în cod să fi le faci pe Omarchy, apoi să faci deploy folosind Helm. Nu ai decât să instalezi Docker pe Omarchy ca să faci și build-ul complet.
COMENTARII:

INPUT: cred că am o problemă. tu nu ai funcționat prin WhatsApp, pentru că m-am trezit că rețeaua era deconectată pe o margini. Aș dori să implementez un mecanism ca, care să repornească rețeaua, dacă se întâmplă iar.
OUTPUT GREȘIT: cred că am o problemă. tu nu ai funcționat prin WhatsApp, pentru că m-am trezit că rețeaua era deconectată pe o margini. Aș dori să implementez un mecanism care să repornească rețeaua, dacă se întâmplă iar.
OUTPUT CORECT: cred că am o problemă. tu nu ai funcționat prin WhatsApp, pentru că m-am trezit că rețeaua era deconectată pe Omarchy. Aș dori să implementez un mecanism care să repornească rețeaua, dacă se întâmplă iar.
COMENTARII: trebuie să te prinzi că, în context, e vorba despre Omarchy, nu despre "o margini", ceea ce este o expresie cu totul fără niciun sens aici.

INPUT: m-am uitat pe PR și impresia mea este că nu ai adresat comentariile ei. Asta înseamnă că... ce înseamnă să adresezi? Înseamnă că trebuie să-i răspunzi la fiecare observație și eventual să zici unde și cum ai fixat-o.
OUTPUT GREȘIT: m-am uitat pe PR și impresia mea este că nu ai adresat comentariile ei. Asta înseamnă că... ce înseamnă să adresezi? Înseamnă că trebuie să-i răspunzi la fiecare observație și eventual să zici unde și cum ai fixat-o.
OUTPUT CORECT: m-am uitat pe PR și impresia mea este că nu ai adresat comentariile ei. Ce înseamnă să adresezi? Înseamnă că trebuie să-i răspunzi la fiecare observație și eventual să zici unde și cum ai fixat-o.
COMENTARII: e clar că aici vorbitorul își schimbă direcția și reformulează ideea și "asta înseamnă că ..." a fost un fals start, apoi s-a răzgândit.

INPUT: Nu știu dacă îmi place ideea ca aceste fișiere să fie răspândite în sistemul de fișiere prin alte directoare. tokens.env poate să stea, în opinia mea, direct în directorul word slash office sau putea să stea direct în fișierul dot nvrk.
OUTPUT GREȘIT: Nu știu dacă îmi place ideea ca aceste fișiere să fie răspândite în sistemul de fișiere prin alte directoare. tokens.env poate să stea, în opinia mea, direct în directorul word slash office sau putea să stea direct în fișierul dot nvrk.
OUTPUT CORECT: Nu știu dacă îmi place ideea ca aceste fișiere să fie răspândite în sistemul de fișiere prin alte directoare. tokens.env poate să stea, în opinia mea, direct în directorul word slash office sau putea să stea direct în fișierul .envrc .
COMENTARII:

INPUT: hai să vedem pe moment tichetele asociate cu Gartling.
OUTPUT GREȘIT: hai să vedem pe moment tichetele asociate cu Gartling.
OUTPUT CORECT: hai să vedem pe moment tichetele asociate cu Gatling.
COMENTARII: Gatling este un tool binecunoscut.

INPUT: Deci tu mi-ai implementat o interfață în mine de comandă. Eu nu țin minte contextele care au sens și vrei să ții minte numele tichetelor sau numele fazelor? Apropo, descrierile contextuale pe care mi le-ai dat ca exemplu sunt extrem de scurte și nu mi readuc în memorie ce făcea tichetul respectiv.
OUTPUT GREȘIT: Deci tu mi-ai implementat o interfață în mine de comandă. Eu nu țin minte contextele care au sens și vrei să ții minte numele tichetelor sau numele fazelor? Apropo, descrierile contextuale pe care mi le-ai dat ca exemplu sunt extrem de scurte și nu mi readuc în memorie ce făcea tichetul respectiv.
OUTPUT CORECT: Deci tu mi-ai implementat o interfață în linie de comandă. Eu nu țin minte contextele care au sens și vrei să ții minte numele tichetelor sau numele fazelor? Apropo, descrierile contextuale pe care mi le-ai dat ca exemplu sunt extrem de scurte și nu mi readuc în memorie ce făcea tichetul respectiv.
COMENTARII:

INPUT: am primit approved la PR. Din păcate, nu pot să fac merge, deoarece trebuie, zice update required. E rar să fie de râs.
OUTPUT GREȘIT: am primit approved la PR. Din păcate, nu pot să fac merge, deoarece trebuie, zice update required. E rar să fie de râs.
OUTPUT CORECT: am primit approved la PR. Din păcate, nu pot să fac merge, deoarece trebuie, zice update required. fir-ar să fie de râs.
COMENTARII: este o expresie a frustrării.

INPUT: în altă sesiune ai folosit automărci. Nu știu dacă funcționează, dar de ce nu ți-a dat prin cap să încerci și tu asta?
OUTPUT GREȘIT: în altă sesiune ai folosit automărci. Nu știu dacă funcționează, dar de ce nu ți-a dat prin cap să încerci și tu asta?
OUTPUT CORECT: în altă sesiune ai folosit automerge. Nu știu dacă funcționează, dar de ce nu ți-a dat prin cap să încerci și tu asta?
COMENTARII:

INPUT: nu trebuie să ne uităm la tichetele rămase pe laptop, ci la... trebuie să ne uităm în gyra, ce tichete avem deschise și asignate la mine.
OUTPUT GREȘIT: nu trebuie să ne uităm la tichetele rămase pe laptop, ci la... trebuie să ne uităm în gyra, ce tichete avem deschise și asignate la mine.
OUTPUT CORECT: nu trebuie să ne uităm la tichetele rămase pe laptop, trebuie să ne uităm în Jira, ce tichete avem deschise și asignate la mine.
COMENTARII:

INPUT: nu înțeleg ce înseamnă secțiunea de luat în calcul în curând. Și uite, în această, în fotografie se vede că am un card care îmi zice continuă implementarea în cod. Din moment ce am o singură opțiune, de ce trebuie să apeși, apăs eu pentru, a continua implementarea în cod.
OUTPUT GREȘIT: nu înțeleg ce înseamnă secțiunea de luat în calcul în curând. Și uite, în această, în fotografie se vede că am un card care îmi zice continuă implementarea în cod. Din moment ce am o singură opțiune, de ce trebuie să apeși pentru a continua implementarea în cod.
OUTPUT CORECT: nu înțeleg ce înseamnă secțiunea de luat în calcul în curând. Și uite, în această, în fotografie se vede că am un card care îmi zice continuă implementarea în cod. Din moment ce am o singură opțiune, de ce trebuie să apăs eu pentru a continua implementarea în cod.
COMENTARII: este vorba de o revenire sau o editare in place. Este clar că ce s-a spus ulterior trebuie să suprascrie ce s-a spus anterior.

INPUT: când mi-arată răspunsul la o ocluzie vizuală. Zona care este răspunsul mi-ar plăcea să fie cumva încercuită sau scoasă în evidență, pentru că la fel pierd, nu mai știu pe care bucată era focusul.
OUTPUT GREȘIT: când mi-arată răspunsul la o ocluzie vizuală. Zona care este răspunsul mi-ar plăcea să fie cumva încercuită sau scoasă în evidență, pentru că la fel pierd, nu mai știu pe care bucată era focusul.
OUTPUT CORECT: când mi-arată răspunsul la o ocluzie vizuală, zona care este răspunsul mi-ar plăcea să fie cumva încercuită sau scoasă în evidență, pentru că la fel pierd, nu mai știu pe care bucată era focusul.
COMENTARII: este clar că prima parte nu avea sens ca o propoziție de sine stătătoare. Nu știu de ce modelul a considerat că acolo se termină prima propoziție.

INPUT: s-a acumulat pentru fiecare filtru o istorie destul de consistentă de feedback. Aș, din păcate, acum se aude cam, durează cam mult fiecare filtru, supărător de mult. Poate că durează mult din cauză că, procesarea este destul de lungă, din cauză că istoria de feedback este destul de lungă și durează mult să fie procesată. Aș dori ca feedback-urile pe care le-am dat pentru fiecare filtru să fie concentrate în prompturi mult mai scurte. dar care să aibă rezultatele dorite. Istoriile feedback-urilor doresc să fie cumva păstrate și persistate. Apropo, sper că definițiile actuale ale filtrelor sunt păstrate în ghid. Dacă nu sunt păstrate în ghid, aranjează încât, înainte de orice modificare, să le păstrezi în ghid. Ideea, ideea este să concentrăm prompturi care generalizează din exemple, să concentrăm prompturile filtrelor prin generalizări și apoi să verificăm că prompturile, să folosim istoria, folosind exemplele care acum sunt expliciți, de exemplu. Deci, după ce încercăm un prompt nou, încercăm să vedem dacă va aduce același rezultat ca cel așteptat pe fiecare exemplu care acum este explicit în istorie.
OUTPUT GREȘIT: s-a acumulat pentru fiecare filtru o istorie destul de consistentă de feedback. Aș, din păcate, acum se aude cam, durează cam mult fiecare filtru, supărător de mult. Poate că durează mult din cauză că, procesarea este destul de lungă, din cauză că istoria de feedback este destul de lungă și durează mult să fie procesată. Aș dori ca feedback-urile pe care le-am dat pentru fiecare filtru să fie concentrate în prompturi mult mai scurte. dar care să aibă rezultatele dorite. Istoriile feedback-urilor doresc să fie cumva păstrate și persistate. Apropo, sper că definițiile actuale ale filtrelor sunt păstrate în ghid. Dacă nu sunt păstrate în ghid, aranjează încât, înainte de orice modificare, să le păstrezi în ghid. Ideea, ideea este să concentrăm prompturi care generalizează din exemple, să concentrăm prompturile filtrelor prin generalizări și apoi să verificăm că prompturile, să folosim istoria, folosind exemplele care acum sunt expliciți, de exemplu. Deci, după ce încercăm un prompt nou, încercăm să vedem dacă va aduce același rezultat ca cel așteptat pe fiecare exemplu care acum este explicit în istorie.
OUTPUT CORECT: s-a acumulat pentru fiecare filtru o istorie destul de consistentă de feedback. Aș, din păcate, acum se aude cam, durează cam mult fiecare filtru, supărător de mult. Poate că durează mult din cauză că, procesarea este destul de lungă, din cauză că istoria de feedback este destul de lungă și durează mult să fie procesată. Aș dori ca feedback-urile pe care le-am dat pentru fiecare filtru să fie concentrate în prompturi mult mai scurte. dar care să aibă rezultatele dorite. Istoriile feedback-urilor doresc să fie cumva păstrate și persistate. Apropo, sper că definițiile actuale ale filtrelor sunt păstrate în git. Dacă nu sunt păstrate în git, aranjează încât, înainte de orice modificare, să le păstrezi în git. Ideea, ideea este să concentrăm prompturi care generalizează din exemple, să concentrăm prompturile filtrelor prin generalizări și apoi să verificăm că prompturile, să folosim istoria, folosind exemplele care acum sunt explicite, de exemplu. Deci, după ce încercăm un prompt nou, încercăm să vedem dacă va aduce același rezultat ca cel așteptat pe fiecare exemplu care acum este explicit în istorie.
COMENTARII:

INPUT: De asemenea, încă există erori fly make. nu știu cum le-ai verificat tu, cred că nu, nu le-ai verificat sau poate nu sunt erori fly make. Nu știu exact ce sistem de feedback am, dar ele încă apar subliniate în bufferul cu codul.
OUTPUT GREȘIT: De asemenea, încă există erori fly make. nu știu cum le-ai verificat tu, cred că nu, nu le-ai verificat sau poate nu sunt erori fly make. Nu știu exact ce sistem de feedback am, dar ele încă apar subliniate în bufferul cu codul.
OUTPUT CORECT: De asemenea, încă există erori flymake. nu știu cum le-ai verificat tu, cred că nu, nu le-ai verificat sau poate nu sunt erori flymake. Nu știu exact ce sistem de feedback am, dar ele încă apar subliniate în bufferul cu codul.
COMENTARII: flymake e un tool binecunoscut in context emacs

INPUT: propun space plus l plus c ca prefix.
OUTPUT GREȘIT: propun space plus l plus c ca prefix.
OUTPUT CORECT: propun Space+l+c ca prefix.
COMENTARII: e clar că aici este vorba de un key stroke.

INPUT: cred că și heading-ul promptului, rândul cu heading-ul promptului poate fi red only. Cum apăs pe enter, textul scris între prompt și heading-ul următor sau finalul de fișier să fie mutat în întregime, într-un heading de tip eu. Și într-adevăr, în fața promptului rămâne rândul de prompt. Practic, eu încercam să integrez într-un outline de tip work mode în mai multe sesiuni îmi place destul de mult evoluției actuale.
OUTPUT GREȘIT: cred că și heading-ul promptului, rândul cu heading-ul promptului poate fi red only. Cum apăs pe enter, textul scris între prompt și heading-ul următor sau finalul de fișier să fie mutat în întregime, într-un heading de tip eu. Și într-adevăr, în fața promptului rămâne rândul de prompt. Practic, eu încercam să integrez într-un outline de tip work mode în mai multe sesiuni îmi place destul de mult evoluției actuale.
OUTPUT CORECT: cred că și heading-ul promptului, rândul cu heading-ul promptului poate fi red only. Cum apăs pe enter, textul scris între prompt și heading-ul următor sau finalul de fișier să fie mutat în întregime, într-un heading de tip eu. Și într-adevăr, în fața promptului rămâne rândul de prompt. Practic, eu încercam să integrez într-un outline de tip org-mode în mai multe sesiuni îmi place destul de mult evoluției actuale.
COMENTARII: org-mode e un instrument standard de lucru cu Emacs

INPUT: îmi apare deseori acea linie cu wrong number of arguments și dacă fac click undeva în zona red only și dacă fac în click în zona urae table, nu știu pentru care motiv. Cred că este legat de ăăă ce am zis eu, recent. Recent. legat de click la începutul rândului.
OUTPUT GREȘIT: îmi apare deseori acea linie cu wrong number of arguments și dacă fac click undeva în zona red only și dacă fac în click în zona urae table, nu știu pentru care motiv. Cred că este legat de ăăă ce am zis eu, recent. Recent. legat de click la începutul rândului.
OUTPUT CORECT: îmi apare deseori acea linie cu wrong number of arguments și dacă fac click undeva în zona read only și dacă fac în click în zona urae table, nu știu pentru care motiv. Cred că este legat de ăăă ce am zis eu, recent. Recent. legat de click la începutul rândului.
COMENTARII:

INPUT: În acest exerpt din Copilot detail se observă că a fost apelat tool-ul view pe niște fișiere Rost, dar nu văd conținutul fișierelor. Este din cauză că în realitate nu a existat output sau ai luat tu o decizie să nu arăți asemenea fișiere.
OUTPUT GREȘIT: În acest exerpt din Copilot detail se observă că a fost apelat tool-ul view pe niște fișiere Rost, dar nu văd conținutul fișierelor. Este din cauză că în realitate nu a existat output sau ai luat tu o decizie să nu arăți asemenea fișiere.
OUTPUT CORECT: În acest exerpt din Copilot detail se observă că a fost apelat tool-ul view pe niște fișiere Rust, dar nu văd conținutul fișierelor. Este din cauză că în realitate nu a existat output sau ai luat tu o decizie să nu arăți asemenea fișiere.
COMENTARII: Rust e un limbaj de programare, cuvantul fișiere trebuia sa dea sugestia la ce se referă

INPUT: Bine, o să încerc să mă loghez cu Anthropic Sonet. Aș vrea cu contul meu personal, de la mihaidotlutescu@gmail.com.
OUTPUT GREȘIT: Bine, o să încerc să mă loghez cu Anthropic Sonnet. Aș vrea cu contul meu personal, de la mihaidotlutescu@gmail.com.
OUTPUT CORECT: Bine, o să încerc să mă loghez cu Anthropic Sonnet. Aș vrea cu contul meu personal, de la mihai.lutescu@gmail.com.
COMENTARII:

INPUT: în continuare. În continuare, văd că nu se respectă principiile slab, funcțiile sunt create, amestecate cu nivele diferite de abstracție. Văd că nu se reflectă, parcă nu se prea respectă nici principiul top down, adică sunt definite întâi funcții mai low level și apoi funcții mai high level. M-am uitat la codul interlui și la fișierele Elisp.
OUTPUT GREȘIT: în continuare. Văd că nu se respectă principiile slab, funcțiile sunt create, amestecate cu nivele diferite de abstracție. Văd că nu se reflectă, parcă nu se prea respectă nici principiul top-down, adică sunt definite întâi funcții mai low-level și apoi funcții mai high-level. M-am uitat la codul interlui și la fișierele Elisp.
OUTPUT CORECT: în continuare, văd că nu se respectă principiile slab, funcțiile sunt create, amestecate cu nivele diferite de abstracție. Văd că nu se reflectă, parcă nu se prea respectă nici principiul top-down, adică sunt definite întâi funcții mai low-level și apoi funcții mai high-level. M-am uitat la codul interlui și la fișierele Elisp.
COMENTARII:

INPUT: văd că insiști pe citirea fișierelor brief.MD. Nu ar trebui să faci asta, nu prea sunt mulțumită către acele fișiere și aș vrea să nu te bazezi pe ele.
OUTPUT GREȘIT: văd că insiști pe citirea fișierelor brief.MD. Nu ar trebui să faci asta, nu prea sunt mulțumită către acele fișiere și aș vrea să nu te bazezi pe ele.
OUTPUT CORECT: văd că insiști pe citirea fișierelor brief.md. Nu ar trebui să faci asta, nu prea sunt mulțumită către acele fișiere și aș vrea să nu te bazezi pe ele.
COMENTARII:

INPUT: măi, m-am logat de câteva ori în slack și de fiecare dată a funcționat cum trebuie. Probabil că în cash sunt mai multe valori, una expirată și altele neexpirat și tu o selectezi mereu pe aia expirată.
OUTPUT GREȘIT: măi, m-am logat de câteva ori în slack și de fiecare dată a funcționat cum trebuie. Probabil că în cash sunt mai multe valori, una expirată și altele neexpirat și tu o selectezi mereu pe aia expirată.
OUTPUT CORECT: măi, m-am logat de câteva ori în slack și de fiecare dată a funcționat cum trebuie. Probabil că în cache sunt mai multe valori, una expirată și altele neexpirat și tu o selectezi mereu pe aia expirată.
COMENTARII: ar trebui sa te prind dupa apropierea fonetica

INPUT: vezi că desincronizarea pare mai profundă, adică și task-ul curent nu s-a mai sincronizat deloc și fereastra copilot detail nu s-a sincronizat, nu a pornit cea curentă și așa mai departe. practică a fost complet blocată toată interfața EMAX.
OUTPUT GREȘIT: vezi că desincronizarea pare mai profundă, adică și task-ul curent nu s-a mai sincronizat deloc și fereastra copilot detail nu s-a sincronizat, nu a pornit cea curentă și așa mai departe. practică a fost complet blocată toată interfața EMAX.
OUTPUT CORECT: vezi că desincronizarea pare mai profundă, adică și task-ul curent nu s-a mai sincronizat deloc și fereastra copilot detail nu s-a sincronizat, nu a pornit cea curentă și așa mai departe. practică a fost complet blocată toată interfața Emacs.
COMENTARII:

INPUT: Când apăs pe Ctrl G, mi se deschide stiva asta de, de debugging. Cred că a rămas așa dintr-o sesiune de babbing sau nu știu de ce, aș vrea să nu mi se mai deschidă stiva.
OUTPUT GREȘIT: Când apăs pe Ctrl G, mi se deschide stiva asta de, de debugging. Cred că a rămas așa dintr-o sesiune de babbing sau nu știu de ce, aș vrea să nu mi se mai deschidă stiva.
OUTPUT CORECT: Când apăs pe Ctrl G, mi se deschide stiva asta de, de debugging. Cred că a rămas așa dintr-o sesiune debuging sau nu știu de ce, aș vrea să nu mi se mai deschidă stiva.
COMENTARII:

INPUT: vreau și o comandă cu care să faci. atât la tab-ul de herder, cât și la numele sesiunii. Cred că au mai fost niște cereri ca să avem numele sesiunii și al tab-ului herder mai scurt și menținut într-o proprietate, în lista de proprietăți a listei curente. Deocamdată văd că nu este folosit în sesiunea curentă. Posibil ca să nu fie actualizat proprietățile retroactiv când a fost implementată.
OUTPUT GREȘIT: vreau și o comandă cu care să faci. atât la tab-ul de header, cât și la numele sesiunii. Cred că au mai fost niște cereri ca să avem numele sesiunii și al tab-ului header mai scurt și menținut într-o proprietate, în lista de proprietăți a listei curente. Deocamdată văd că nu este folosit în sesiunea curentă. Posibil ca să nu fie actualizat proprietățile retroactiv când a fost implementată.
OUTPUT CORECT: vreau și o comandă cu care să faci. atât la tab-ul de herdr, cât și la numele sesiunii. Cred că au mai fost niște cereri ca să avem numele sesiunii și al tab-ului header mai scurt și menținut într-o proprietate, în lista de proprietăți a listei curente. Deocamdată văd că nu este folosit în sesiunea curentă. Posibil ca să nu fie actualizat proprietățile retroactiv când a fost implementată.
COMENTARII: herdr e un tool bine cunoscut, iar tabul de header nu are sens, dar tabul de herdr are

INPUT: Cred că după ce am făcut revert la buffer, s-a pierdut copilot underscore name.
OUTPUT GREȘIT: Cred că după ce am făcut revert la buffer, s-a pierdut copilot underscore name.
OUTPUT CORECT: Cred că după ce am făcut revert la buffer, s-a pierdut copilot_name.
COMENTARII:

INPUT: legat de punctul A. Legat de punctul A, hai să o luăm out of band, să facem exercițiul acesta întâi pe stage și pe urmă pe producție. Pentru asta o să creăm în gyra două subtaskuri. care se vor reflecta în EMAX ca două subheading-uri ale heading-ului curent pentru task-ul curent. Legat de punctul B, legat de retenția backup-urilor, să confirmăm, nu știu, ce ai învețat? vedere când zici să confirmări, dar sunt de acord, să confirmări. Cheia de criptate rea backup-ului, care acum este în prod. Ok, hai să implementăm sugestia lui. Atașamentele Geira nu expiră, sugerează mutarea lor într-un storage restricționat. Bine, dar care ar fi acel storage restricționat? dacă va fi nevoie de restaurant pro să se facă prin IDops. A cui e sugestia asta a ta? Nu știu de ce să complicăm lucrurile cu IDops, pentru că tot noi executăm tichetele IDops. Legat de punctul C, da, sunt de acord să actualizăm descrierea PR-ului. Deocamdată, deocamdată nu-i dăm ping lui Andrei.
OUTPUT GREȘIT: legat de punctul A. Legat de punctul A, hai să o luăm out of band, să facem exercițiul acesta întâi pe stage și pe urmă pe producție. Pentru asta o să creăm în gyra două subtaskuri. care se vor reflecta în EMAX ca două subheading-uri ale heading-ului curent pentru task-ul curent. Legat de punctul B, legat de retenția backup-urilor, să confirmăm, nu știu, ce ai învețat? vedere când zici să confirmări, dar sunt de acord, să confirmări. Cheia de criptate rea backup-ului, care acum este în prod. Ok, hai să implementăm sugestia lui. Atașamentele Geira nu expiră, sugerează mutarea lor într-un storage restricționat. Bine, dar care ar fi acel storage restricționat? dacă va fi nevoie de restaurant pro să se facă prin IDops. A cui e sugestia asta a ta? Nu știu de ce să complicăm lucrurile cu IDops, pentru că tot noi executăm tichetele IDops. Legat de punctul C, da, sunt de acord să actualizăm descrierea PR-ului. Deocamdată, deocamdată nu-i dăm ping lui Andrei.
OUTPUT CORECT: legat de punctul A. Legat de punctul A, hai să o luăm out of band, să facem exercițiul acesta întâi pe stage și pe urmă pe producție. Pentru asta o să creăm în gyra două subtaskuri. care se vor reflecta în Emacs ca două subheading-uri ale heading-ului curent pentru task-ul curent. Legat de punctul B, legat de retenția backup-urilor, să confirmăm, nu știu, ce ai învețat? vedere când zici să confirmări, dar sunt de acord, să confirmări. Cheia de criptate rea backup-ului, care acum este în prod. Ok, hai să implementăm sugestia lui. Atașamentele Geira nu expiră, sugerează mutarea lor într-un storage restricționat. Bine, dar care ar fi acel storage restricționat? dacă va fi nevoie de restaurant pro să se facă prin IDops. A cui e sugestia asta a ta? Nu știu de ce să complicăm lucrurile cu IDops, pentru că tot noi executăm tichetele IDops. Legat de punctul C, da, sunt de acord să actualizăm descrierea PR-ului. Deocamdată, deocamdată nu-i dăm ping lui Andrei.
COMENTARII: e foarte frustrant ca nu recunoști ca EMAX se refera de fapt la Emacs

INPUT: parcă nu mai funcționează codul. nu mai funcționează răspunsurile, adică răspund în Emax, selectezi un răspuns, în caz de față yes, dar nu se trimite la sesiunea corespunzătoare. Ce Dumnezeu ai stricat codul acesta, că funcționeau foarte bine răspunsurile în Emax. am tot răspuns yes la tichetul, la întrebarea de pe tichetul 20485 și sesiunea nu a primit răspunsul. Pe urmă, aveam și un feedback vizual când selectam un răspuns yes sau no. Heading-ul pentru răspuns îmi arăta cuvântul, răspunsă pentru întrebările. De ce ai modificat codul ăsta, că funcționa foarte bine?
OUTPUT GREȘIT: parcă nu mai funcționează codul. nu mai funcționează răspunsurile, adică răspund în Emax, selectezi un răspuns, în caz de față yes, dar nu se trimite la sesiunea corespunzătoare. Ce Dumnezeu ai stricat codul acesta, că funcționeau foarte bine răspunsurile în Emax. am tot răspuns yes la tichetul, la întrebarea de pe tichetul 20485 și sesiunea nu a primit răspunsul. Pe urmă, aveam și un feedback vizual când selectam un răspuns yes sau no. Heading-ul pentru răspuns îmi arăta cuvântul, răspunsă pentru întrebările. De ce ai modificat codul ăsta, că funcționa foarte bine?
OUTPUT CORECT: parcă nu mai funcționează codul. Ăă, nu mai funcționează răspunsurile, adică răspund în Emacs, selectezi un răspuns, în caz de față yes, dar nu se trimite la sesiunea corespunzătoare. Ce Dumnezeu ai stricat ăă codul acesta, că funcționeau foarte bine răspunsurile în Emacs. am tot răspuns yes la ăăă tichetul, la întrebarea de pe tichetul 20485 și sesiunea nu a primit răspunsul. Pe urmă, aveam și un feedback vizual când selectam un răspuns yes sau no. Heading-ul pentru răspuns îmi arăta cuvântul, răspunsă pentru întrebările. De ce ai modificat codul ăsta, că funcționa foarte bine?
COMENTARII: Foarte frustrant sa nu corectezi Emax in Emacs