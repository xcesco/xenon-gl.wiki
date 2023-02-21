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
