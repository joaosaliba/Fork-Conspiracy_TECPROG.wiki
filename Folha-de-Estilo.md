### 1. Objetivo
Este documento tem como objetivo deixar explicito como o projeto Conspiracy deve ser programado,as técnicas, padrões e estilo a serem usados. 

### 2. Como deve ser feito
No projeto será utilizada a linguagem c++. Como uma boa prática de programação todos os métodos, marcadores, variáveis, classes, constantes, exceções, coleções, nomenclatura, sintaxe e os comentários devem seguir o idioma padrão da linguagem, neste caso o inglês. 

### 3. Nomenclatura 
**3.1** Use snake_case para os nomes de variáveis, objetos  e parâmetros.

``` C++

//bom exemplo
	side = door_side;
//exemplo ruim
	doorEffect = new Audio("assets/sounds/DOOR.wav", "EFFECT", 90);
```
**3.2** Use CamelCase em nome de classes e métodos
``` C++
    //bom exemplo
    void updatePaperQuantity(int newValue)

    //exemplo ruim
   void update_paper_quantity(int newValue)

``` 


**3.3** Use SCREAMING_SNAKE_CASE para nomes de constantes;

``` C++

    //bom exemplo
const double PI = 3.14159;
    //exemplo ruim
const double pi = 3.14159;


```
**3.4** O nome do métodos deve representar o que ele faz usando um Verbo.

``` C++

    //bom exemplo
    private list<Tile> find_connection_step(list<Tile> visited, Tile end_point)

    //exemplo ruim
    private boolean conneceted(Player begin)

 ```
**3.5** O nome de variáveis deve representar o que ela faz usando um Verbo e sobre que entidade ela faz.
exemplo  bom 
 
```
//exemplo bom
  
  uma variável para contar  pessoas
  exemplo  cont_person. 

```
**3.6** O nome de classes  deve representar que classe ela representa no mundo real. 

```
por exemplo uma classe para pessoa:
  Person.  

```
### 4.Formatação
**4.1** Use 1 tab para identar, ou 2 espaços.

``` C++
    //bom exemplo
int main() {
    if (a == b) {
        cout << "They\'re equal!" << endl; 
    } 
    return 0;
}

``` 
**4.2** Os parenteses devem ser um na frente do metódo outro identado com  o primeiro.

``` C++
  
// bom exemplo 
 int main() {
           ...
 }  
// exemplo ruim 
 
   int main (){
         ...
   vaquinha(x){
           ...
           }
//exemplo ruim

 int main() {
   if (a == b){
   cout << "They\'re equal!" << endl; 
 } 
 return 0;
}

```

**4.3**Linhas devem conter até 100 caracteres.

``` C++

//bom exemplo

if(collision_manager::instance.verify_collision_with_guards(this)) {
      set_enabled(false);
}

//exemplo ruim

FinishPoint* finishPoint =FinishPoint*)CollisionManager::instance.verifyCollisionWithFinishPoints(this);
```

**4.4** A chave de abertura deve ficar em frente dos parâmetros, loops ou condicionais (um espaço), e os fechamentos de chave devem estar na linha abaixo do código.

```C++
//bom exemplo

if(finish_point != NULL) {
    	if(finish_point->get_alien_names().find("V") != std::string::npos) {   
             in_position = True;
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

**4.5** Em Loops deve haver um espaço depois do ponto e vírgula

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

**4.6** Usa espaços em volta dos operadores e comparadores = , : e ?.
 Use spaces around operators, comparators, = , : and ?.

``` C++

    //bom exemplo
    neighbors[i] = neighbors[i] & 0xFFFFFF;

    //exemplo ruim
    if(neighbools[3])
	   position+=8;

```

**4.7** Não use espaços antes dos símbolos , )]  e nem depois dos símbolos ([.

``` C++

    //bom exemplo
if(doorSide.compare("DOWN") == 0) {
...
}

    //exemplo ruim
if(doorSide.compare ( "DOWN" )  == 0 ){
...
}

```

### 5. Comentários

**5.1** Comentários devem começar com letra maiúscula e terminar com ponto final 
  e representar a partir dos agentes do mundo real uma  explicação do por que aquele método ou classe esta sendo utilizado. 
     //bom exemplo
    //This method verify the player's move.

    //exemplo ruim
    //this method verify the player's move

**5.2**  Deve ter um espaço entre o  começo da frase e o símbolos de comentário
    //bom exemplo
    // This method starts the game.

    //exemplo ruim
    //This method starts the game.

**5.3** Comentários de uma linha devem começar com: "//".

    //bom exemplo
    // This method verify the player's points.

    //exemplo ruim
    /* This method verify the player's points.*/

**5.4** Comentários de duas ou mais linhas devem começar com: "/*" e terminar com: "*/"

    //bom exemplo
    /* This method checks if the player died,
    and returns the number of remaining lives.*/

    //exemplo ruim
    // This method checks if the player died,
    // and returns the number of remaining lives.

### 6. Cabeçalho

**6.1** Todos os arquivos precisam de cabeçalho.

**6.2** Deve ser escrito nas primeiras linhas de cada classe

**6.3** O cabeçalho deve conter o objetivo da classe , date e autor da ultima alteração

     //bom exemplo    
    // Objective: Main class application.
     //Author : Barry Oda
    // Date : 05/08/2017
    
### 7. Padrões GIT

**7.1** Nome da Branch deve seguir o padrão do nome do propietário seguido do estilo que está sendo aplicado
      
     //bom exemplo
renatoStyleSheet

     //exemplo ruim
renato1-1

**7.2** Os commits devem seguir o padrão : nome da técnica aplicada + 'in' + nome do arquivo modificado

     //bom exemplo
 "style sheet in header"
     
     //exemplo ruim
 "modificando arquivo"
