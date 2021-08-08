If there is a colon(`:`) in front of the route, it means that it isn't literally but a variable

URL: `api.johannespour.de`

## `GET` Ressource
### All Posts:
#### Data
```
route: /posts
```
#### Titles
```
route: /posts/titles
```
#### count
```
route: /posts/count
```

### Certain Post:
#### by `title`
```
route: /post/:title
```
#### by `index`
```
route: /post/index/:index
```
#### Logo
```
route: /post/:title/logo
```
#### Banner
```
route: /post/:title/banner
```