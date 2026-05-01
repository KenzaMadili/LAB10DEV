# NavigationDrawerDemo (Auteur : MADILI Kenza)

Application Android démontrant l'implémentation d'un **Navigation Drawer** avec Material Design 3.



https://github.com/user-attachments/assets/347c67f2-9cb2-4234-8a08-741a22fb10af


---

## Objectifs du lab

- Mettre en place un Navigation Drawer avec `DrawerLayout` et `NavigationView`
- Intégrer une `MaterialToolbar` comme barre d'action principale
- Naviguer entre plusieurs fragments via le menu latéral
- Appliquer un thème Material3 cohérent sur toute l'application

---

## Structure du projet

```
app/
├── manifests/
│   └── AndroidManifest.xml
├── java/com/example/navigationdrawerdemo/
│   ├── MainActivity.kt           # Activité principale, gestion du drawer
│   ├── BlankFragment.kt          # Fragment 1
│   ├── BlankFragment2.kt         # Fragment 2
│   ├── FragmentList.kt           # Fragment avec liste d'items
│   └── MyItemRecyclerViewAdapter.java
└── res/
    ├── layout/
    │   ├── activity_main.xml     # Layout principal avec DrawerLayout
    │   ├── fragment_blank.xml    # Layout Fragment 1
    │   └── fragment_blank2.xml   # Layout Fragment 2
    ├── menu/
    │   └── activity_main_drawer.xml  # Menu du navigation drawer
    └── values/
        └── themes.xml            # Thème Material3
```

---

## Technologies utilisées

| Composant | Description |
|---|---|
| `DrawerLayout` | Conteneur principal qui gère l'ouverture/fermeture du drawer |
| `NavigationView` | Menu latéral avec items cliquables |
| `MaterialToolbar` | Barre d'action Material3 remplaçant la ActionBar système |
| `Fragment` | Chaque section de contenu est un fragment indépendant |
| `FragmentManager` | Gère les transactions entre fragments |

---

## Fonctionnement

### Navigation Drawer
Le drawer s'ouvre en appuyant sur l'icône hamburger dans la toolbar. Il contient trois entrées de navigation :
- **Fragment 1** — écran simple avec titre centré
- **Fragment 2** — écran simple avec titre centré
- **Liste** — fragment affichant une liste de 10 items

### Gestion des fragments
`MainActivity` implémente `NavigationView.OnNavigationItemSelectedListener`. À chaque sélection d'un item, un `replace()` est effectué dans le `FrameLayout` `@id/contenu`, puis le drawer se ferme automatiquement.

```kotlin
override fun onNavigationItemSelected(item: MenuItem): Boolean {
    when (item.itemId) {
        R.id.nav_fragment1 -> supportFragmentManager.beginTransaction()
            .replace(R.id.contenu, BlankFragment()).commit()
        // ...
    }
    drawerLayout.closeDrawer(GravityCompat.START)
    return true
}
```

### Toolbar
La `MaterialToolbar` est liée à l'activité via `setSupportActionBar()`. Sans cet appel, Android affiche la ActionBar système par-dessus le layout XML.

```kotlin
val toolbar = findViewById<MaterialToolbar>(R.id.toolbar)
setSupportActionBar(toolbar)
toolbar.setNavigationOnClickListener {
    drawerLayout.openDrawer(GravityCompat.START)
}
```

---

## Thème Material3

Le thème est défini dans `res/values/themes.xml` avec le parent `Theme.Material3.Light.NoActionBar` :

```xml
<style name="Theme.NavigationDrawerDemo" parent="Theme.Material3.Light.NoActionBar">
    <item name="colorPrimary">#1A237E</item>
    <item name="colorOnPrimary">#FFFFFF</item>
    <item name="colorSecondary">#26C6DA</item>
    <item name="colorSurface">#FFFFFF</item>
    <item name="android:colorBackground">#F6F8FC</item>
    <item name="android:statusBarColor">#1A237E</item>
</style>
```

> **Important :** Le parent `NoActionBar` est obligatoire pour éviter le conflit entre la ActionBar système et la `MaterialToolbar` définie dans le layout.

---

## Dépendances requises

Dans `build.gradle (app)` :

```gradle
implementation 'androidx.appcompat:appcompat:1.6.1'
implementation 'com.google.android.material:material:1.10.0'
implementation 'androidx.drawerlayout:drawerlayout:1.2.0'
```

---

## Points d'attention

- Ne pas oublier `setSupportActionBar(toolbar)` dans `onCreate` — c'est la cause la plus fréquente d'affichage incorrect de la toolbar.
- Le thème doit utiliser `NoActionBar` comme parent, sinon deux barres s'affichent.
- `drawerLayout` doit être initialisé **avant** tout appel à `openDrawer` ou `closeDrawer`.
