Dokumentacja todoRoutes

# todoRoutes.route("/getMaterials").get...
* pobiera obiekty Materials o wskazanych polach, sortując je według kodu materiału alfabetycznie

# todoRoutes.route("/getMaterials/filterPrice").get...
* pobiera obiekty Materials filtorwane w zakresie ceny minimalnej oraz maksymalnej, sortując je według kodu materiału alfabetycznie

# todoRoutes.route("/getMaterials/selectCategory").get...
* pobiera obiekty Materials o wskazanych polach, o wybranej kategorii, sortując je według wskazanego sortowania 

# todoRoutes.route("/addMaterial").post...
* dodaje nowy obiekt Material

# todoRoutes.route("/getMaterials/addToCart").get...
* dodaje wybrany materiał do koszyka

# todoRoutes.route("/getMaterials/getCart").get...
* pobiera aktualną zawartość koszyka

# todoRoutes.route("/getMaterials/updateCart").get...
* uaktualnia dane koszyka

# todoRoutes.route("/addSummary").post
* dodaje podsumowanie zamówienia do BD

# todoRoutes.route("/getOrders").get
* zwraca podsumowania zamówień z BD 