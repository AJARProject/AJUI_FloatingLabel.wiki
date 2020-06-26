L’utilisation du composant est relativement simple. Il nécessite que vous ajoutiez l’objet de formulaire **FLabel_obj** au formulaire cible. Ensuite, vous devez appeler la méthode AJUI_FloatingLabel_main dans les objets de formulaires cibles en n’oubliant pas d’activer les événements dont le composant a besoin. Pour finir, libre à vous d’ajouter les propriétés (voir ci-dessus) ou de laisser appliquer les valeurs par défaut.

```4d
Form.target:=OBJECT Get name (Object current)
Form.placeholder:=OBJECT Get placeholder (*;Form.target)
Form.activColor:=0x000C13DF
Form.inactivColor:=0x00AAAAAA
AJUI_FloatingLabel_main (Form)
```