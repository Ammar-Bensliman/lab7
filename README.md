# lab7
# TP Android — Galerie de Stars

## Objectif

L'objectif de ce TP est de créer une **application Android complète** permettant d'afficher une galerie de stars (personnalités célèbres) sous forme de liste avec images circulaires, notes, filtrage par nom, et animations d'introduction.

L'apprenant découvrira :

- le **RecyclerView** et le pattern **ViewHolder**,
- la gestion des **adapters personnalisés**,
- les **animations** dans Android,
- l'utilisation de **Glide** pour le chargement d'images distantes,
- la mise en œuvre d'un **filtrage dynamique** via une barre de recherche (`SearchView`).

---

## Étape 1 — Structure du projet

### Création du projet

1. Ouvrir **Android Studio** → *New Project* → *Empty Activity*.
2. Nom : `StarsApp`, Package : `com.example.starsapp`, Language : **Java**, Min SDK : **API 21**.
3. Cliquer sur **Finish**.

### Dépendances (`build.gradle` module)

```groovy
dependencies {
    implementation 'androidx.recyclerview:recyclerview:1.3.2'
    implementation 'com.github.bumptech.glide:glide:4.16.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.16.0'
    implementation 'de.hdodenhof:circleimageview:3.1.0'
}
```

> Synchroniser le projet après ajout des dépendances.

### Permission Internet (`AndroidManifest.xml`)

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

### Structure des packages

```
com.example.starsapp/
├── model/
│   └── Star.java
├── dao/
│   └── IStarDao.java
├── service/
│   └── StarService.java
├── adapter/
│   └── StarAdapter.java
├── SplashActivity.java
└── ListActivity.java
```

---

## Étape 2 — Écran de démarrage animé (SplashActivity)

### Layout `activity_splash.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/colorPrimary">

    <ImageView
        android:id="@+id/logoSplash"
        android:layout_width="150dp"
        android:layout_height="150dp"
        android:layout_centerInParent="true"
        android:src="@drawable/ic_star" />

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_below="@id/logoSplash"
        android:layout_centerHorizontal="true"
        android:text="Stars"
        android:textColor="#FFFFFF"
        android:textSize="28sp"
        android:textStyle="bold" />
</RelativeLayout>
```

### Animation `res/anim/rotate_scale.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <rotate
        android:duration="1000"
        android:fromDegrees="0"
        android:pivotX="50%"
        android:pivotY="50%"
        android:toDegrees="360" />
    <scale
        android:duration="1000"
        android:fromXScale="0.5"
        android:fromYScale="0.5"
        android:pivotX="50%"
        android:pivotY="50%"
        android:toXScale="1.0"
        android:toYScale="1.0" />
</set>
```

### `SplashActivity.java`

```java
public class SplashActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_splash);

        ImageView logo = findViewById(R.id.logoSplash);
        Animation anim = AnimationUtils.loadAnimation(this, R.anim.rotate_scale);
        logo.startAnimation(anim);

        new Handler(Looper.getMainLooper()).postDelayed(() -> {
            startActivity(new Intent(SplashActivity.this, ListActivity.class));
            finish();
        }, 2000);
    }
}
```

> Déclarer `SplashActivity` comme launcher dans `AndroidManifest.xml`.

---

## Étape 3 — Modèle de données (Classe Star)

### `Star.java`

```java
package com.example.starsapp.model;

public class Star {

    private int id;
    private String nom;
    private String imageUrl;
    private float note; // de 0 à 5

    public Star() {}

    public Star(int id, String nom, String imageUrl, float note) {
        this.id = id;
        this.nom = nom;
        this.imageUrl = imageUrl;
        this.note = note;
    }

    // Getters & Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getNom() { return nom; }
    public void setNom(String nom) { this.nom = nom; }

    public String getImageUrl() { return imageUrl; }
    public void setImageUrl(String imageUrl) { this.imageUrl = imageUrl; }

    public float getNote() { return note; }
    public void setNote(float note) { this.note = note; }
}
```

---

## Étape 4 — Interface DAO Générique

### `IDao.java`

```java
package com.example.starsapp.dao;

import java.util.List;

public interface IDao<T> {
    boolean create(T o);
    boolean update(T o);
    boolean delete(T o);
    T findById(int id);
    List<T> findAll();
}
```

### `IStarDao.java`

```java
package com.example.starsapp.dao;

import com.example.starsapp.model.Star;
import java.util.List;

public interface IStarDao extends IDao<Star> {
    List<Star> findByName(String name);
}
```

---

## Étape 5 — Couche service (StarService)

### `StarService.java`

```java
package com.example.starsapp.service;

import com.example.starsapp.dao.IStarDao;
import com.example.starsapp.model.Star;

import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

public class StarService implements IStarDao {

    private List<Star> stars = new ArrayList<>();
    private static StarService instance;
    private int lastId = 0;

    private StarService() {
        // Données de test
        create(new Star(++lastId, "Kate Bosworth",
                "https://upload.wikimedia.org/wikipedia/commons/thumb/4/4d/Kate_Bosworth_2012.jpg/220px-Kate_Bosworth_2012.jpg", 2.5f));
        create(new Star(++lastId, "Scarlett Johansson",
                "https://upload.wikimedia.org/wikipedia/commons/thumb/6/60/Scarlett_Johansson_2010.jpg/220px-Scarlett_Johansson_2010.jpg", 4.5f));
        create(new Star(++lastId, "Tom Cruise",
                "https://upload.wikimedia.org/wikipedia/commons/thumb/3/33/Tom_Cruise_by_Gage_Skidmore_2.jpg/220px-Tom_Cruise_by_Gage_Skidmore_2.jpg", 4.0f));
        create(new Star(++lastId, "Angelina Jolie",
                "https://upload.wikimedia.org/wikipedia/commons/thumb/a/ad/Angelina_Jolie_2_June_2014_%28cropped%29.jpg/220px-Angelina_Jolie_2_June_2014_%28cropped%29.jpg", 5.0f));
    }

    public static StarService getInstance() {
        if (instance == null) instance = new StarService();
        return instance;
    }

    @Override
    public boolean create(Star o) {
        return stars.add(o);
    }

    @Override
    public boolean update(Star o) {
        for (int i = 0; i < stars.size(); i++) {
            if (stars.get(i).getId() == o.getId()) {
                stars.set(i, o);
                return true;
            }
        }
        return false;
    }

    @Override
    public boolean delete(Star o) {
        return stars.removeIf(s -> s.getId() == o.getId());
    }

    @Override
    public Star findById(int id) {
        return stars.stream().filter(s -> s.getId() == id).findFirst().orElse(null);
    }

    @Override
    public List<Star> findAll() {
        return stars;
    }

    @Override
    public List<Star> findByName(String name) {
        return stars.stream()
                .filter(s -> s.getNom().toLowerCase().contains(name.toLowerCase()))
                .collect(Collectors.toList());
    }
}
```

---

## Étape 6 — Adapter et RecyclerView

### Layout item `item_star.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:padding="12dp">

    <de.hdodenhof.circleimageview.CircleImageView
        android:id="@+id/imgStar"
        android:layout_width="70dp"
        android:layout_height="70dp"
        android:src="@drawable/ic_star" />

    <LinearLayout
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:layout_marginStart="16dp"
        android:orientation="vertical"
        android:gravity="center_vertical">

        <TextView
            android:id="@+id/tvNom"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textSize="16sp"
            android:textStyle="bold"
            android:textAllCaps="true" />

        <RatingBar
            android:id="@+id/ratingBar"
            style="?android:attr/ratingBarStyleSmall"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:isIndicator="true"
            android:numStars="5"
            android:stepSize="0.5" />
    </LinearLayout>
</LinearLayout>
```

### `StarAdapter.java`

```java
package com.example.starsapp.adapter;

import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.view.animation.AnimationUtils;
import android.widget.RatingBar;
import android.widget.TextView;

import androidx.annotation.NonNull;
import androidx.recyclerview.widget.RecyclerView;

import com.bumptech.glide.Glide;
import com.example.starsapp.R;
import com.example.starsapp.model.Star;
import de.hdodenhof.circleimageview.CircleImageView;

import java.util.List;

public class StarAdapter extends RecyclerView.Adapter<StarAdapter.StarViewHolder> {

    private List<Star> stars;
    private Context context;

    public StarAdapter(Context context, List<Star> stars) {
        this.context = context;
        this.stars = stars;
    }

    public void setStars(List<Star> stars) {
        this.stars = stars;
        notifyDataSetChanged();
    }

    @NonNull
    @Override
    public StarViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(context).inflate(R.layout.item_star, parent, false);
        return new StarViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull StarViewHolder holder, int position) {
        Star star = stars.get(position);
        holder.tvNom.setText(star.getNom());
        holder.ratingBar.setRating(star.getNote());

        Glide.with(context)
                .load(star.getImageUrl())
                .placeholder(R.drawable.ic_star)
                .into(holder.imgStar);

        // Animation slide-in
        holder.itemView.startAnimation(
                AnimationUtils.loadAnimation(context, R.anim.item_animation));
    }

    @Override
    public int getItemCount() { return stars.size(); }

    static class StarViewHolder extends RecyclerView.ViewHolder {
        CircleImageView imgStar;
        TextView tvNom;
        RatingBar ratingBar;

        public StarViewHolder(@NonNull View itemView) {
            super(itemView);
            imgStar  = itemView.findViewById(R.id.imgStar);
            tvNom    = itemView.findViewById(R.id.tvNom);
            ratingBar = itemView.findViewById(R.id.ratingBar);
        }
    }
}
```

### Animation item `res/anim/item_animation.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <translate
        android:duration="400"
        android:fromXDelta="-100%"
        android:toXDelta="0%" />
    <alpha
        android:duration="400"
        android:fromAlpha="0.0"
        android:toAlpha="1.0" />
</set>
```

---

## Étape 7 — Activité principale (ListActivity)

### Layout `activity_list.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</LinearLayout>
```

### Menu `res/menu/menu_list.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <item
        android:id="@+id/action_search"
        android:title="Rechercher"
        android:icon="@android:drawable/ic_menu_search"
        app:showAsAction="ifRoom|collapseActionView"
        app:actionViewClass="androidx.appcompat.widget.SearchView" />
</menu>
```

### `ListActivity.java`

```java
package com.example.starsapp;

import android.os.Bundle;
import android.view.Menu;
import android.view.MenuItem;

import androidx.appcompat.app.AppCompatActivity;
import androidx.appcompat.widget.SearchView;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.RecyclerView;

import com.example.starsapp.adapter.StarAdapter;
import com.example.starsapp.service.StarService;

public class ListActivity extends AppCompatActivity {

    private StarAdapter adapter;
    private StarService service = StarService.getInstance();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_list);

        RecyclerView rv = findViewById(R.id.recyclerView);
        rv.setLayoutManager(new LinearLayoutManager(this));
        adapter = new StarAdapter(this, service.findAll());
        rv.setAdapter(adapter);
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.menu_list, menu);

        MenuItem searchItem = menu.findItem(R.id.action_search);
        SearchView searchView = (SearchView) searchItem.getActionView();

        searchView.setOnQueryTextListener(new SearchView.OnQueryTextListener() {
            @Override
            public boolean onQueryTextSubmit(String query) { return false; }

            @Override
            public boolean onQueryTextChange(String newText) {
                adapter.setStars(service.findByName(newText));
                return true;
            }
        });
        return true;
    }
}
```

---

## Étape 8 — AndroidManifest.xml final

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.starsapp">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.AppCompat.Light.DarkActionBar">

        <activity
            android:name=".SplashActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity android:name=".ListActivity" android:exported="false" />
    </application>
</manifest>
```

---

## Résumé des concepts couverts

| Concept | Fichier(s) concerné(s) |
|---|---|
| RecyclerView + Adapter | `StarAdapter.java`, `activity_list.xml` |
| Pattern ViewHolder | `StarAdapter.StarViewHolder` |
| Glide (images distantes) | `StarAdapter.onBindViewHolder()` |
| Images circulaires | `CircleImageView` dans `item_star.xml` |
| Animations (splash + items) | `rotate_scale.xml`, `item_animation.xml` |
| SearchView (filtrage) | `ListActivity.onCreateOptionsMenu()` |
| DAO générique | `IDao.java`, `IStarDao.java` |
| Singleton Service | `StarService.getInstance()` |
