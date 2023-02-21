Matrice per le trasformazioni in opengl. Opengl usa il sistema right handed (vedi 
[matrix.pdf](https://github.com/xcesco/xenon-gl/files/10798175/matrix.pdf) ).

  
![MatrixXVect-300x71](https://user-images.githubusercontent.com/8819631/220469998-a46d489f-4797-4eeb-a8c2-d3a13dece2fc.gif)

Come si vede dall'immagine di sopra, i vettori vengono accodati alle matrici. Per essere utilizzabili con le matrici prodotte dalla libreria OpenGL di Android le coordinate devono essere gestite in ordine column-major
  
Matrix math utilities. These methods operate on OpenGL ES format matrices and vectors stored in float arrays.
  
Matrices are 4 startX 4 column-vector matrices stored in column-major order:
  
```
m[offset +  0] m[offset +  4] m[offset +  8] m[offset + 12]
m[offset +  1] m[offset +  5] m[offset +  9] m[offset + 13]
m[offset +  2] m[offset +  6] m[offset + 10] m[offset + 14]
m[offset +  3] m[offset +  7] m[offset + 11] m[offset + 15]
```

Vectors are 4 row startX 1 column column-vectors stored in order:
 
```
v[offset + 0]
v[offset + 1]
v[offset + 2]
v[offset + 3]
```

## RotationType
Tipo di rotazione. Ne esiste una per ogni asse.

### Rotazione asse X
![rotazioneX](https://user-images.githubusercontent.com/8819631/220471202-2c8427bf-117a-4ad8-a395-7b810424fb0b.png)

### Rotazione asse Y
![rotazioneY](https://user-images.githubusercontent.com/8819631/220471305-191da91e-63bf-49db-b759-f9c9090a27ca.png)

### Rotazione asse Z
![rotazioneZ](https://user-images.githubusercontent.com/8819631/220471337-16cad52e-4f70-4e05-9ebb-c3257c4f57b1.png)

## rotate
Moltiplica la matrice attualmente in corso (M) per la matrice di rotazione (R) i cui parametri sono stati passati a questo metodo. Gli angoli sono espressi in gradi.

```
M'= M startX R
```

Un esempio:

![rotations_example](https://user-images.githubusercontent.com/8819631/220471864-72055afd-090e-40ee-9e6c-d09004f6a839.jpg)

Le rotazioni ammesse avvengono sui tre assi startX, startY, z:

### Rotazione asse X:
	
<table>
<tr>
<td><img src="https://user-images.githubusercontent.com/8819631/220472113-4f01d5eb-22e6-4c3e-a84e-e1455ed11ee0.png"/></td>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220472182-7a5fb87a-8009-469a-b21e-40aee7500ad2.png"/></td>
</tr>
</table>

### Rotazione asse Y:
	
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220472688-db2ec79a-a6d4-451c-9df8-5969c2b45d95.png"/></td>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220472804-9f57d0d0-55ff-476a-a8d0-19cf239497d3.png"/>
</td>
</tr>
</table>

### Rotazione asse Z:
	
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220472908-2879933f-43d4-4afc-9af9-8f64d1abe8c5.png"/></td>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220473012-63e9ac2c-346a-45f2-9644-1b33951517bd.png"/>
</td>
</tr>
</table>

## buildPerspectiveProjectionMatrix
Costruisce una matrice di proiezione.

![camera_elements_example](https://user-images.githubusercontent.com/8819631/220473399-f66d9d47-9dcd-48fb-adf2-6021c5399340.jpg)

## buildRotationMatrix
Imposta la matrice come matrice di rotazione. L'angolo è espresso in gradi.

Un esempio:

![rotations_example](https://user-images.githubusercontent.com/8819631/220473751-6688319e-8a4f-4b4e-94d3-e7b222743903.jpg)

Le rotazioni ammesse avvengono sui tre assi startX, startY, z:

### Rotazione asse X:
	
<table>
<tr>
<td><img src="https://user-images.githubusercontent.com/8819631/220472113-4f01d5eb-22e6-4c3e-a84e-e1455ed11ee0.png"/></td>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220472182-7a5fb87a-8009-469a-b21e-40aee7500ad2.png"/></td>
</tr>
</table>

### Rotazione asse Y:
	
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220472688-db2ec79a-a6d4-451c-9df8-5969c2b45d95.png"/></td>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220472804-9f57d0d0-55ff-476a-a8d0-19cf239497d3.png"/>
</td>
</tr>
</table>

### Rotazione asse Z:
	
<table>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220472908-2879933f-43d4-4afc-9af9-8f64d1abe8c5.png"/></td>
<td>
<img src="https://user-images.githubusercontent.com/8819631/220473012-63e9ac2c-346a-45f2-9644-1b33951517bd.png"/>
</td>
</tr>
</table>

## translate
Trasla la matrice attuale.

![translationMatrix](https://user-images.githubusercontent.com/8819631/220475292-bf917fe3-f18f-4b53-97a7-716c79135769.png)

Per traslare solo lungo un asse, basta impostare il modulo ad 1 e mettere il rispettivo fattore alla traslazione desiderata. Si è scelta questa soluzione in quanto è la più flessibile.

## multiply
Effettua la moltiplicazione della matrice per un vettore.

![MatrixXVect-300x71](https://user-images.githubusercontent.com/8819631/220476951-c50a27a8-9747-4a4e-b7b9-62953c7317be.gif)

## scaling
Definisce una matrice che effettua lo scaling.

![scalingMatrix](https://user-images.githubusercontent.com/8819631/220477923-b9f78109-4ef5-400f-a96f-2701b963cfae.png)

## buildFrustumMatrix
Crea una matrice per il frustum associato.

![projection_example](https://user-images.githubusercontent.com/8819631/220481539-19685542-4389-4e88-8998-cf455b4c3f8d.gif)





	

