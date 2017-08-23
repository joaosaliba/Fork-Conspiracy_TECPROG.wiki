### Folha de Estilo 

Este documento é uma lista de convenções de código para serem usado no projeto Conspiracy.


### 1. Nomeação 
**1.1** Use camelCase para os nomes de variáveis, objetos , métodos e parâmetros.

``` C++

//bom exemplo
	side = doorSide;
   //exemplo ruim
	door_effect = new Audio("assets/sounds/DOOR.wav", "EFFECT", 90);
```

**1.2** Use SCREAMING_SNAKE_CASE para nomes de constantes;

``` C++

    //bom exemplo
const double PI = 3.14159;
    //exemplo ruim
const double pi = 3.14159;


```
**1.3** O nome do métodos deve representar o que ele faz usando um Verbo.

``` C++

    //bom exemplo
    private List<Tile> findConnectionStep(List<Tile> visited, Tile endPoint)

    //exemplo ruim
    private boolean conneceted(Player begin)

 ```
**1.4** O nome de variavies  deve representar o que ela faz usando um Verbo e sobre que entidade ela faz.
exemplo  bom 
 
```
 //exemplo bom
 uma variável para contar  pessoas
exemplo  cont_pessoa. 

  //exemplo ruim   ter mais de um nome a 
  cont neste caso a variável não representa sobre quem ela atua. 
```
** uma variável pode ter mais de um nome a depender do contexto, uma mudanca no contexto pode fazer com que ela mude seu nome. 
**1.5** O nome de classes  deve representar que classe ela representa no mundo real. 
por
```
  exemplo uma classe para pessoa.
Pessoa.  
```
### 2.Formatação
**2.1** Use TAB (4 espaços) para identar.

``` C++
    //bom exemplo
int main()  {
 if (a == b)  {
 cout << "They\'re equal!" << endl; 
} 
return 0;
 }
**2.2** paranteses 
  os parenteses devem ser um na frente do metódo outro identado com  o primeiro.
``` 
// bom exemplo 
 int main(){
           ...
           }  
// exemplo ruim 
 ```
int main (){
         ...
   vaquinha(x){
           ...
           }
    //exemplo ruim

```
    int main()  {
 if (a == b)  {
 cout << "They\'re equal!" << endl; 
} 
return 0;
 }

```










**2.2**Linhas devem conter menos que 100 caracteres.

``` C++

    //bom exemplo
if(CollisionManager::instance.verifyCollisionWithGuards(this)){
setEnabled(false);
}

    //exemplo ruim
FinishPoint* finishPoint =FinishPoint*)CollisionManager::instance.verifyCollisionWithFinishPoints(this);
```

**2.4** A chave de abertura deve ficar em frente dos parâmetros, loops ou condicionais (um espaço), e os fechamentos de chave devem estar na linha abaixo do código.

```C++

    //bom exemplo
if(finishPoint != NULL) {
    	if(finishPoint->getAlienNames().find("V") != std::string::npos) {   
inPosition = True;
}
 }
    //exemplo ruim
if(finishPoint != NULL) 
{
    	if(finishPoint->getAlienNames().find("V") != std::string::npos)
 {   
inPosition = True;
} }

```

**2.5** Em Loops deve haver um espaço depois do ponto e vírgula

```C++

    //bom exemplo
    for(int i=0; i<neighbors.length; i++) {
    	neighbors[i] = neighbors[i] & 0xFFFFFF;
    }

    //exemplo ruim
    for(int i = 0;i<sprites.length;i++) {
    	sprites[i] = new Sprite(digitizerFrames[i], 286, 196, bigSpriteSheet, 16, 32);
    }

```

**2.6** Usa espaços em volta dos operadores e comparadores = , : e ?.
 Use spaces around operators, comparators, = , : and ?.

``` C++

    //bom exemplo
    neighbors[i] = neighbors[i] & 0xFFFFFF;

    //exemplo ruim
    if(neighbools[3])
	   position+=8;

```

**2.7** Não use espaços antes dos símbolos , )]  e nem depois dos símbolos ([.

``` C++

    //bom exemplo
if(doorSide.compare("DOWN")== 0){
...
}

    //exemplo ruim
if(doorSide.compare ( "DOWN" )  == 0){
...
}

```

#### 3. Comentários

**3.1** Comentários devem começar com letra maiúscula e terminar com ponto final 
  e representar a partir dos agentes do mundo real uma  explicação do por que aquele método ou classe esta sendo utilizado. 
     //bom exemplo
    //This method verify the player's move.

    //exemplo ruim
    //this method verify the player's move

**3.2**  Deve ter um espaço entre o  começo da frase e o símbolos de comentário
    //bom exemplo
    // This method starts the game.

    //exemplo ruim
    //This method starts the game.

3.3 Comentários de uma linha devem começar com: "//".

    //bom exemplo
    // This method verify the player's points.

    //exemplo ruim
    /* This method verify the player's points.*/

3.4 Comentários de duas ou mais linhas devem começar com: "/*" e terminar com: "*/"

    //bom exemplo
    /* This method checks if the player died,
    and returns the number of remaining lives.*/

    //exemplo ruim
    // This method checks if the player died,
    // and returns the number of remaining lives.

### 4. Cabeçalho

**4.1** Todos os arquivos precisam de cabeçalho.

**4.2** Deve ser escrito nas primeiras linhas de cada classe

**4.3** O cabeçalho deve conter o objetivo da classe , date e autor da ultima alteração

     //bom exemplo    
    // Objective: Main class application.
     //Author : Barry Oda
    // Date : 05/08/2017
    
