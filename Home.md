Le projet est en cours de développement.
# banches
La branche master et la branche UI bindent l'ui à un stubrepository
La branche storage sert à la persistance des données reçu par le reseau.
La branche network sera crée prochainement et gérera retrofit.

# inspiration
Le projet à été forké de CongBaDo/Dagger-Retrofit-RxJava afin de ne pas perdre de temps à réinstaller toutes les dependencies nécessaires (retrofit, dagger, rxRetrofit etc)
L'architecture est basée sur la clean architecture exposée ici https://proandroiddev.com/how-to-implement-a-clean-architecture-on-android-2e5e8c8e81fe. Cet article a été recommandé par le chapter leader Android d'Europcar. L'inspiration a surtout été faite sur l'UI du sample project pour avoir une recycler view présentable.

#Test
les test unitaires ne font pas d'assert. Je sais qu'il est possible de faire des assert sur rxJava mais je n'ai pas eu le temps de me documenter à ce sujet.
Le 08/09 en retestant la branche Storage, j'ai constaté que l'import de Realm ne se fait plus sur mon PC. J'image q'un rebuild complet devrait résoudre le problème



