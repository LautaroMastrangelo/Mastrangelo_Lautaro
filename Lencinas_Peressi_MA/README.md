# Ejercicio 3.
### Explicar porqué dicha arquitectura es incapaz de aprender el XOR correctamente.
- Es incapaz porque ReLU no funciona con instrucciones que no son linealmente separables, XOR es una de ellas, se divide en dos grupos ( [0,0], [1,1] ) y ( [1,0], [0,1] )

![XOR Problem](https://imgs.search.brave.com/eePQusMBZVn8CZ6YzmC4e3YSEgDyIn5os9jKaOLge9o/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9pLnNz/dGF0aWMubmV0L1FM/NUhxLnBuZw)
- ReLU solo es capaz de trazar lineas rectas, las cuales no pueden separar los elementos de tal forma que los pertenecientes al mismo grupo queden en el mismo lado, esto provoca que la arquitectura no pueda directamente aprender.

![ReLU Function](https://imgs.search.brave.com/Kdsds3RkVPiEEVxrzfpWhO-UdQGsJBXjSbjkZTdc6CI/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9tZWRp/YS5nZWVrc2Zvcmdl/ZWtzLm9yZy93cC1j/b250ZW50L3VwbG9h/ZHMvMjAyNjA0MTUx/NjEzMDQ1MTM2NDIv/UmVsdS1hY3RpdmF0/aW9uLWZ1bmN0aW9u/LnBuZw)
- Si comparamos tanto la primera imagen como la segunda, podemos ver que las rectas que provee ReLU no son capaces de dividir las clasificaciones correctamente.

# Ejercicio 6.
### Explicar porqué dicha arquitectura es capaz de aprender el XOR correctamente.
- Con esta arquitectura se modifica el uso de la función de activación para usar Tanh en lugar de ReLU. 
- Esta función es capaz de dividir ambos grupos modificando sus entradas para agruparlas de forma tal que ( [0,0], [1,1] ) y ( [1,0], [0,1] ) queden juntos respectivamente.

![Tahn Function](https://imgs.search.brave.com/g7SMwEVt4pTrCQaoFYuYreUEq5AN_S_NoJaS6G_RLuk/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9tZWRp/YS5nZWVrc2Zvcmdl/ZWtzLm9yZy93cC1j/b250ZW50L3VwbG9h/ZHMvMjAyNTAyMTQx/NzE4MTc2NTI0NjIv/dGFuaC5wbmc)
- El hecho de poder dividir de forma apropiada los grupos del XOR permite a la red neuronal aprender sobre la misma instrucción y en consecuencia ser capaz de responder con mucha precisión.
