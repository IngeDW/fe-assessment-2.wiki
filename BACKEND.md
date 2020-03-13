# WEEk 2

### Command line

Command line interfaces = via commandos communiceren met computer
pwd = command waar werk je nu in
:q! = uit vi/stoppen
mkdir = directory aanmaken/mapje in finder
touch = file aanmaken (file.css)
cd .. = file omhoog (cd ../folder)
cd = file naar beneden

Git doet aan version controle.
Commit changes
Waar, wanneer en wat ging er fout door wie

* git init
* git status
* git add (all = git add . )
* git log (geeft overzicht van commits van verleden)

show hidden files = ls -a

eerst git ignore (bijv. node_modules)\
	.env
	node_modules

* Dan: git commit -m ”Initial commit”

Geheime info = zet vertrouwelijke info in .env file
MONGO_DB_PASSWORD=secret


Nieuwe branch aanmaken en selecteren:
git checkout -b feature/somthing


Github repository =  je remote
Push  project

git push origin master
origin = naam repositoty





# WEEk 3

### HTTP

query komt van user (data van die user)

http is protocol

console -> network -> alle request van user zichtbaar

Status code:
* 400 bad request
* 404 not found
* 200 OK
* 301 moved permanently

res.statusCode - 200

Verschillende requests:
* create: post, put
* read: get
* update: patch
* delete: delecte

Mime type = wat de server toestaat aan verschillende soorten content (content type tag)
text/html (type en subtype)\


Static bestanden in een static map! (html,css,img)

# WEEK 4

### Templating 

Templating mengt html met data
Syntax:
<%= title %>

EJS kan JavaScript gebruiken in HTML
Syntax:
<% JS %>

# WEEK 5

### Sessions

Is beetje hetzelfde als cookies. De server slaat de cookies op bij de client (producten in winkelmandje bijv.). 
Zodat je niet steeds hoeft te inloggen. Je logt in -> server zeg je bent ingelogd -> stuurt cookie terug naar client en weer terug? 

`npm install express-session`
`SESSION_SECRET=ILIKECATS`

```javascript
app.use(session({
  secret: process.env.session_secret
}))
```

