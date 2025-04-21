# UI Manager
it is mainly the ui creation convention tuto

## BASIC STUFF : 
### The UIManager class is set as a variable in the GameManager abstract class:
The gameManager abstract class require to override the function
```c#
protected override void OnUIManagerCreated() {}
```
the `OnUIManagerCreated()` function is called on the <u><b>Awake</b></u> after the creation of the UIManager variable.<br>
You are supposed to Generate the game UI in this function.<br>
<br>
All the <b>Generated data</b> is must be a child of an SO_UIData.<br>
You can use the function 
```c#
GenerateUIData(SO_UIData data, Transform parentTr);
``` 
***

### EXEMPLE :
```c#
// In MainMenuManager.cs
public class MainMenuManager : GameManager
{
    [SerializeField] SO_UIBossMenu m_uiBossMenu;
    [SerializeField] Transform m_mainMenuCanvasTr;

    protected override void OnUIManagerCreated()
    {
        m_uiManager.GenerateUIData(m_uiBossMenu, m_mainMenuCanvasTr);
    }
}

```
```c#
// In SO_UIBossMenu.cs
[CreateAssetMenu(fileName = "BossMenu", menuName = "UIManager/BossMenu")]
public class SO_UIBossMenu : SO_UIData
{
    public Button bossSelectionNavigation;
    public UIBossMenu menuBasePrefab;

    public override UIDataResult Init(Transform spawnParentTr)
    {
        UIBossMenu bossMenu = Object.Instantiate(menuBasePrefab, spawnParentTr);
        bossMenu.Init(this);
        return new(bossMenu.gameObject);
    }
}
```
```c#
// In UIBossMenu.cs
public class UIBossMenu : UIMenuBase
{
    public void Init(SO_UIBossMenu data)
    {
        // ... setup menu
    }
```