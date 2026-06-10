LAB 18 - ViewModel et LiveData en Android
Application Android Java qui montre pourquoi une variable classique est perdue lors d'une rotation d'ecran, quelles sont les limites de onSaveInstanceState(), et comment ViewModel + LiveData resolvent proprement les changements de configuration.

Objectifs couverts
Variable classique dans l'Activity : perdue apres recreation.
onSaveInstanceState() : utile pour un petit etat UI, mais limite et non adapte aux objets lourds.
ViewModel : conserve dans le ViewModelStore pendant les changements de configuration.
LiveData : observable lifecycle-aware, met a jour l'UI seulement quand le LifecycleOwner est actif.
MutableLiveData vs LiveData : ecriture interne, exposition en lecture.
setValue() depuis le thread UI et postValue() depuis un thread background.
Scenarios : rotation, recreation, changement de theme, process death.
Dependances Jetpack
Le lab utilise Jetpack Lifecycle 2.10.0 :

implementation 'androidx.lifecycle:lifecycle-viewmodel:2.10.0'
implementation 'androidx.lifecycle:lifecycle-livedata:2.10.0'
Lancer
Ouvrir ce dossier dans Android Studio, puis lancer l'application.

Depuis PowerShell :

.\gradlew.bat assembleDebug
