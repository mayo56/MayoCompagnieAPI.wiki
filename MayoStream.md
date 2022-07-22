# Description
Mayo stream est un site de streaming de vidéo comme YouTube. Ici le but n'est pas de copier YouTube mais de s'en inspirer afin d'acquérir des connaissances sur le transfère de vidéo via des requêtes https.

**_Relier au réseau de MayoCompagnie, il vous faudra un compte pour accéder au contenue_**

# À quoi ça sert ?
À la même utilité que YouTube, celui-ci permet de regarder du contenue audio visuel gratuitement en ligne

# Utilisation
Base de l'url
```
/stream
```
## Obtenir les informations de vidéos
`GET`
```
/stream/info/:id
```
Renvoie: 
### __Si existante__
`status:200`
```json
{
  "data" : {
    "id" : "id de la vidéo",
    "name" : "nom de la vidéo",
    "extention" : "extention de fichier vidéo",
  }
}
```
### __Si inexistante__ 
`status:404`
```json
{
  "error": "video not found"
}
```
## Obtenir la vidéo
`GET`
```
/stream/:id
```
Renvoie: 
### __Si existante__
`status:200`
```
Fichier vidéo
```
### __Si inexistante__ 
`status:404`
```
Error: ENOENT: no such file or directory
```
## Poster une vidéo
`POST`
```
/stream/post
```
__Requit:__
```json
{
  "file" : "ici, le fichier vidéo",
  "name" : "Nom de la vidéo"
}
```
Renvoie: 
### __Si vidéo reçu__
`status:200`
```txt
Ok !
```
### __Si vidéo manquante__ 
`status:401`
```json
{
  "error": "Don't have video"
}
```
### __Si body.name manquant__
`Status:401`
```json
{
  "error" : "no data detected"
}
```
## Recevoir les vidéos correspondant à une recherche
`GET`
```
/stream/search/:name
```
Renvoie: 
### __Si vidéos correspondant au nom__
`status:200`
```json
{
  "videos": [
    {
      "id": "id de la vidéo",
      "name": "nom de la vidéo",
      "extention": "extention de la vidéo"
    },
    ...
  ]
}
```
### __Si rien ne correspond__ 
`status:200`
```json
{
  "noVideo": "Aucune vidéo trouvé."
}
```
## Obtenir des vidéos (page home)
`GET`
```
/stream/videos/random
```
### Renvoie:
`status 200`
```json
{
  "videos": [
    {
      "id": "id de la vidéo",
      "name": "nom de la vidéo",
      "extention": "extension de vidéo"
    },
    ...
  ]
}
```
## Obtenir d'autres vidéo (sauf celle donnés)
`GET`
```
/stream/videos/random/another
```
Requit:
```json
{
  "videosIDs": ["id1", "id2",...]
}
```
Renvoie
### __Si ids donnés__
`status 200`
```json
{
  "videos": [
    {
      "id": "id de la vidéo",
      "name": "nom de la vidéo",
      "extention": "extension de vidéo"
    },
    ...
  ]
}
```
### __Si pas d'ids données__
`status 401`
```json
{
  "error": "No ids detected for send anothers videos"
}
```