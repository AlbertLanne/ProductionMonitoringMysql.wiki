# Bugs XXXXX

 ## Résumé du bug :
> Erreur entre l’api et le front end avec l'utilisation d'axioset la fonction require en font-
>end le (15/1/20) – (18/1/20).
>
 
![](requirebug.png)

```
“Uncaught SyntaxError: Cannot use import statement outside a module” 
```

- Pourtant les requêtes HTTP avec postman fonctionne 
![](axios.png)

Personne touché | temps perdu
------------ | -------------
Albert | 8h
Alexis | 4h

---

### solutions :
> Première solution trouver par Alexis qui était d'utiliser Browserify 
>(comme webpack). Mais nous avons plutot retirer browserify pour utiliser fetch en front end 
>pour les requêtes front end - api
>
>
![](frontend.png)
- Le Data est bien présent sur la page web avec Browserify

---
#### Le code avec fetch
- Code :

```js
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
```

---

#### Ressources utilisé
- [Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
