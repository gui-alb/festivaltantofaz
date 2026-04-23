# festival

## Alterações:

1. Import errado em *views.py*<br>
![img.png](img.png)
2. Pedaço de código incompleto em <u>concerto_view</u><br>
![img_1.png](img_1.png)
3. Inconsistencia entre urls.py e views.py
   
    - url.py estava definido uma url para palcos que não tinha uma view e havia uma view definida para dias que não havia rota em urls.py nem ficheiro html. Portanto implementei o ficheiro html e adicionei a url
4. Faltava implementar o redirecionamento para a pagina do concerto nas paginas dias e palcos.
   - `href="{% url 'concerto' concerto.id %}"`