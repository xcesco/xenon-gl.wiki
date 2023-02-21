# BitmapUtility

## compositeWithMask(Bitmap rgbBitmap, Bitmap maskBitmap)

Prende l'immagine rgbBitmap e vi applica la bitmap maskBitmap per filtrare i pixel. Se nella seconda maschera un pixel è nero, indica che il relativo pixel in rgbBitmap è trasparente. Se è bianco, allora il relativo pixel in rgbBitmap è valido.

| ![rgbImage](https://user-images.githubusercontent.com/8819631/220322893-9c9b12f7-829f-462b-970f-936a3e4db62c.png) 	| + 	| ![maskImage](https://user-images.githubusercontent.com/8819631/220322943-c9546bb6-f8e0-459a-9eee-d5026c994541.png) 	| = 	| ![result](https://user-images.githubusercontent.com/8819631/220322982-9a1517d3-b346-484a-972b-ebc3de1cb9c7.png) 	|
|-------------------------------------------------------------------------------------------------------------------	|---	|--------------------------------------------------------------------------------------------------------------------	|---	|-----------------------------------------------------------------------------------------------------------------	|

## compositeWithMask(int rgbColor, Bitmap maskBitmap, MaskType mask)

Prende il colore color e vi applica la bitmap maskBitmap per filtrare i pixel. Se nella seconda maschera un pixel è nero, indica che il relativo pixel in rgbBitmap è trasparente. Se è bianco, allora il relativo pixel in rgbBitmap è valido.

Rispetto al metodo con due bitmap, questo è molto più efficiente se vogliamo semplicemente applicare una maschera ad una bitmap basata su un colore.

| ![rgbImage](https://user-images.githubusercontent.com/8819631/220322893-9c9b12f7-829f-462b-970f-936a3e4db62c.png) 	| + 	| ![maskImage](https://user-images.githubusercontent.com/8819631/220322943-c9546bb6-f8e0-459a-9eee-d5026c994541.png) 	| = 	| ![result](https://user-images.githubusercontent.com/8819631/220322982-9a1517d3-b346-484a-972b-ebc3de1cb9c7.png) 	|
|-------------------------------------------------------------------------------------------------------------------	|---	|--------------------------------------------------------------------------------------------------------------------	|---	|-----------------------------------------------------------------------------------------------------------------	|

