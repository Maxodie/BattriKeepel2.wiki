## Persistent Entity System
You can create persistent entities and store either their ID or their class

## BASIC STUFF : 
#### the EntityManager is a singleton wich can be used by doing :
```c#
EntityManager.Get()
```
***

persistent entity creation definition :
```c#
public EntityID CreatePersistentEntity<TEntity>(out TEntity outEntity, params object[] variadicArgs) where TEntity : IGameEntity
```
* **EntityID** : the return type, equivalent to an int, corresponds to the ID of the persistent entity
* **TEntity** : a template class using the IGameEntity interface; note that the template will be deducted by default using the outEntity parameter, so you can either ignore it or use it for an ambiguous class.
* **out TEntity** : the entity result parameter
* **params object[] variadicArgs** : the optional parameters of the class constructor
***

verify the existence of a persistent entity
```c#
public bool IsEntityExisting<TEntity>(TEntity entityToCheck) where TEntity : IGameEntity
```
or
```c#
public bool IsEntityExisting(EntityID id)
```

### EXEMPLE :
```c#
//exemple of a persistent entity
class BigManager : IGameEntity
{
    public int health = 100;

    public void TakeDamage(int amount)
    {
        health -= amount;
    }

}


public class GameManager : GameEntityMonoBehaviour
{
    BigManager bigManager;
    int id;
    void Start()
    {
        // exemple with one entity
        // creation :
        id = EntityManager.Get().CreatePersistentEntity(out bigManager);

        // basic use
        bigManager.TakeDamage(25);

        // get it from the storage with his id
        BigManager get = EntityManager.Get().GetEntity<BigManager>(id);
        Log.Info<GameManagerLogger>("entity 0 hp : " + get.health);
    }
}
```