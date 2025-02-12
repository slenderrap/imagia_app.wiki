# Wiki de imagIA - Aplicació Android

## Descripción
**imagIA** és una aplicació Android que permet capturar imatges des del dispositiu mòbil i enviar-les a un servidor d'intel·ligència artificial (IA) per al seu processament. La IA està allotjada al IETI Cloud de l'Institut Esteve Terradas i és accessible mitjançant una API.

## Característiques
- Captura d'imatges mitjançant la càmera del dispositiu.
- Selecció d'imatges des de la galeria.
- Enviament d'imatges al servidor via API.
- Recepció i visualització dels resultats processats per la IA.

## Requisits
- Dispositiu Android amb versió **8.0 (Oreo)** o superior.
- Connexió a Internet.
- Permís per accedir a la càmera i l'emmagatzematge.

## Instal·lació
1. Clona aquest repositori al teu ordinador:
   ```sh
   git clone https://github.com/slenderrap/imagia_app.git
   ```
2. Obre el projecte amb **Android Studio**.
3. Assegura't de tenir instal·lat el SDK d'Android necessari.
4. Compila i executa l'aplicació en un dispositiu o emulador.

## Arquitectura
L'aplicació segueix el patró **MVVM (Model-View-ViewModel)** per mantenir una estructura clara i modular:
- **Model:** Gestiona la lògica de dades i crides a la API.
- **View:** Activitats i fragments que representen la interfície d'usuari.
- **ViewModel:** Gestiona la lògica de presentació i la comunicació entre el Model i la View.

## Tecnologies Utilitzades
- **Kotlin** - Llenguatge de programació principal.
- **CameraX** - Gestió de la càmera.

## API
L'aplicació es comunica amb el servidor mitjançant una API REST. Exemple de crida:
```sh
POST /upload
Content-Type: multipart/form-data
Body: {
  "image": [arxiu d'imatge]
}
```
### Resposta:
```json
{
  "status": "success",
  "message": "Imatge processada correctament",
  "result": "[Resultat IA]"
}
```

## Contribució
1. Fes un **fork** del repositori.
2. Crea una nova branca: `git checkout -b feature-nova`.
3. Fes els canvis i puja'ls: `git commit -m "Afegida nova funcionalitat"`.
4. Envia un **pull request**.


