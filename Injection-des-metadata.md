Dans le fichier webpack.config.js qui se trouve dans la racine du projet
```javascript
        new HtmlWebpackPlugin({
            filename: "acces.html",
            title: "Hôtel | Accès",
            meta: {title: "Hôtel Chambord adresse", 
                  description: "Venez découvrir notre palace de luxe en plein centre de Paris, 
                                de la quartier de la vielle ville, venez nous voir a cette adresse: 
                                Chambord 1 place des impasse 75000 Paris", 
                   keywords:"Hôtel Chambord, Luxe, place, arts deco, adresse"},
            template: path.join(__dirname, "./src/pages/acces/acces.html"),
            chunks: ["acces", "footer", "navbarLeft", "navbarTop"],
        }),
```