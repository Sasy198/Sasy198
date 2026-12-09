<a name="TOP"></a>

<a href="#EN">🇬🇧 English</a>
🤍
<a href="#IT">🇮🇹 Italiano</a>

<a name="EN"></a>

<!-- English -->
# 👋 Hi, I'm Sal!

🎓 Fifth-year student in **Computer Science and Telecommunications** at ITI Renato Elia (Castellammare di Stabia, Italy).
💻 I love turning ideas into working code, one commit at a time.
🌍 Italian native speaker, fluent in English: I document my projects in both languages.

## 🙋 About Me

I'm in my final year of technical high school, and I'm moving from writing small scripts to building complete web applications. I like understanding *why* code works, not just making it run: I'd rather ship a simpler project I can fully explain than a clever one I copied without understanding.

This GitHub profile is where I collect my school projects, experiments and notes, and where I practise working like a real developer: clean commits, readable documentation and teamwork.

## 🎒 Education

| 🏫 School | 📚 Course | 📅 Year |
|:--|:--|:--|
| ITI Renato Elia, Castellammare di Stabia | Computer Science and Telecommunications | 5th year (final) |

## 🌱 What I'm Learning

In my TPSIT course (Technology and Design of Computer and Telecommunication Systems) I'm studying how a modern backend is built:

* 🐍 **Python and FastAPI**: routes, path and query parameters, HTTP methods and status codes
* 🛡️ **Pydantic**: strict validation of incoming data (types, ranges, allowed values, custom rules)
* 🔌 **REST Web APIs**: designing clear endpoints with correct GET, POST, PUT, PATCH and DELETE semantics
* 🎨 **Jinja2 and JavaScript `fetch()`**: server-side rendered pages with dynamic CRUD operations
* 💾 **JSON persistence**: saving related entities to file, keeping references consistent
* 📦 **Virtual environments and `requirements.txt`**: reproducible setups, never global installs
* 🐙 **Git and GitHub**: repositories, commits, collaboration and documentation

## 🚀 Featured Project

### 🦹 Supervillains Bounty Board

A web application built with my team **Bounty Bytes💰** for the TPSIT Winter Break Project 2026/2027. It works as the central database of a superhero agency: it tracks the most dangerous supervillains, records their misdeeds and calculates how the bounty on their heads grows.

| 🧩 Feature | 📝 Details |
|:--|:--|
| 🗂️ Entities | `supervillains` (alias, bounty, capture status) and `misdeeds` (linked to a villain, with description, severity and bounty bonus) |
| 🔌 REST API | Full CRUD on both entities, correct HTTP verbs and status codes (200, 201, 404, 422) |
| 🛡️ Validation | Pydantic schemas: non-negative bounties and bonuses, referential integrity between misdeeds and villains |
| 🖥️ Interface | Jinja2 pages with dynamic operations through JavaScript `fetch()` |
| 💾 Storage | Structured JSON file, no database yet |
| 📖 Docs | Interactive Swagger UI available at `/docs` |

<!--📂 Repository: [link to the project repository] -->

## ⚙️ How I Work

* 🧱 **Modular code**: separate files for the app entry point, schemas, storage and routers, never one giant `main.py`
* ✨ **Clean formatting**: tabs for indentation and Unix (LF) line endings in every file
* 🧊 **One virtual environment per project**, with a `requirements.txt` and `venv/` kept out of the repository
* 🧪 **Test every route**: I check each endpoint from Swagger UI, including the error cases
* 💬 **Documentation matters**: a README should let someone else run the project in minutes

## 🎯 Goals

* 🔬 Master backend development and clean REST API design
* 🗄️ Move from JSON files to relational databases
* 🌍 Keep improving my English by documenting my projects
* 🎓 Continue my studies abroad after graduation

## 📫 Get in Touch

* 📧 Email: salvatorecaraviello123@gmail.com

<a href="#TOP">&utrif; top &utrif;</a>

---

<a name="IT"></a>

<!-- Italiano -->
# 👋 Ciao, sono Sal!

🎓 Studente di quinta superiore in **Informatica e Telecomunicazioni** all'ITI Renato Elia (Castellammare di Stabia).
💻 Amo trasformare le idee in codice funzionante, un commit alla volta.
🌍 Madrelingua italiano, buon livello di inglese: documento i miei progetti in entrambe le lingue.

## 🙋 Chi Sono

Sono all'ultimo anno di istituto tecnico e sto passando dagli script a piccole applicazioni web complete. Mi piace capire *perché* il codice funziona, non solo farlo girare: preferisco consegnare un progetto più semplice che so spiegare fino all'ultima riga, piuttosto che uno brillante copiato senza capirlo.

Questo profilo GitHub raccoglie i miei progetti scolastici, i miei esperimenti e i miei appunti, ed è il posto dove mi esercito a lavorare come un vero sviluppatore: commit puliti, documentazione leggibile e lavoro di squadra.

## 🎒 Formazione

| 🏫 Scuola | 📚 Indirizzo | 📅 Anno |
|:--|:--|:--|
| ITI Renato Elia, Castellammare di Stabia | Informatica e Telecomunicazioni | 5° anno (ultimo) |

## 🌱 Cosa Sto Imparando

Nel corso di TPSIT (Tecnologie e Progettazione di Sistemi Informatici e di Telecomunicazioni) sto studiando come si costruisce un backend moderno:

* 🐍 **Python e FastAPI**: rotte, path e query parameter, metodi HTTP e codici di stato
* 🛡️ **Pydantic**: validazione rigorosa dei dati in ingresso (tipi, intervalli, valori ammessi, regole personalizzate)
* 🔌 **REST Web API**: progettazione di endpoint chiari con la giusta semantica di GET, POST, PUT, PATCH e DELETE
* 🎨 **Jinja2 e JavaScript `fetch()`**: pagine renderizzate lato server con operazioni CRUD dinamiche
* 💾 **Persistenza su JSON**: salvataggio di entità correlate su file, mantenendo coerenti i riferimenti
* 📦 **Ambienti virtuali e `requirements.txt`**: setup riproducibili, mai installazioni globali
* 🐙 **Git e GitHub**: repository, commit, collaborazione e documentazione

## 🚀 Progetto in Evidenza

### 🦹 Supervillains Bounty Board

Una web application realizzata con il mio team **Bounty Bytes💰** per il Winter Break Project 2026/2027 di TPSIT. Funziona come il database centrale di un'agenzia di supereroi: schedare i super-criminali più pericolosi, registrare le loro malefatte e calcolare come cresce la taglia sulla loro testa.

| 🧩 Funzionalità | 📝 Dettagli |
|:--|:--|
| 🗂️ Entità | `supervillains` (alias, taglia, stato di cattura) e `misdeeds` (collegate a un criminale, con descrizione, gravità e bonus taglia) |
| 🔌 REST API | CRUD completo su entrambe le entità, verbi HTTP e status code corretti (200, 201, 404, 422) |
| 🛡️ Validazione | Schemi Pydantic: taglie e bonus non negativi, integrità referenziale tra malefatte e criminali |
| 🖥️ Interfaccia | Pagine Jinja2 con operazioni dinamiche tramite JavaScript `fetch()` |
| 💾 Archiviazione | File JSON strutturato, ancora nessun database |
| 📖 Documentazione | Swagger UI interattiva su `/docs` |

<!--📂 Repository: [link al repository del progetto]-->

## ⚙️ Come Lavoro

* 🧱 **Codice modulare**: file separati per avvio dell'app, schemi, storage e router, mai un unico `main.py` gigante
* ✨ **Formattazione pulita**: tabulazioni per l'indentazione e fine riga Unix (LF) in ogni file
* 🧊 **Un ambiente virtuale per progetto**, con `requirements.txt` e `venv/` fuori dal repository
* 🧪 **Test di ogni rotta**: controllo ogni endpoint da Swagger UI, compresi i casi di errore
* 💬 **La documentazione conta**: un README deve permettere a un altro di avviare il progetto in pochi minuti

## 🎯 Obiettivi

* 🔬 Padroneggiare lo sviluppo backend e il design di REST API pulite
* 🗄️ Passare dai file JSON ai database relazionali
* 🌍 Migliorare il mio inglese documentando i miei progetti
* 🎓 Proseguire gli studi all'estero dopo il diploma

## 📫 Contatti

* 📧 Email: salvatorecaraviello123@gmail.com

<a href="#TOP">&utrif; su &utrif;</a>
