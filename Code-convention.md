# 🧠 Code Conventions

These code conventions ensure clean, consistent, and maintainable code across all team members using **JetBrains Rider** in Unity projects.

---

### **Line Length**
Code lines must not exceed **120 characters** to maintain readability across different screen sizes.

---

### **File Names**
All **file** and **folder** names use **UpperCamelCase**.

---

### **Bracket Placement**
Braces are placed on a **new line**.

```csharp
public class ExampleScript
{

}
```

---

### **Namespaces**
- Namespace names use **UpperCamelCase**.
- Must match the folder structure.
- Each class must be inside a namespace.

```csharp
namespace ExampleNamespace
{
    public class ExampleScript : MonoBehaviour
    {

    }
}
```

- Separate system and custom namespaces with a blank line:

```csharp
using System.Collections;
using UnityEngine;

using Project.Framework.Utils;
using Project.Gameplay.LaneSystem;
```

---

### **Classes**
- Class names use **UpperCamelCase**.
- Every class must include a `<summary>`.
- Use `[RequireComponent]` when calling `GetComponent<>()` on `this`.

```csharp
/// <summary>
/// Class description.
/// </summary>
[RequireComponent(typeof(ExampleComponent))]
public class ExampleScript : MonoBehaviour
{
    private void Awake()
    {
        ExampleComponent exampleComponent = GetComponent<ExampleComponent>();
    }
}
```

---

### **Functions**
- Use **UpperCamelCase**.
- Every function must have a `<summary>`, including parameters and return values.

```csharp
/// <summary>
/// Function description.
/// </summary>
/// <param name="parameter">Parameter value.</param>
/// <returns>Return value.</returns>
public string ExampleFunction(string parameter)
{
    return $"Test {parameter}";
}
```

- Use expression-bodied members for one-liners:

```csharp
public void ExampleFunction() => SecondExampleFunction();
```

---

### **Variables**

#### Naming Rules

| Type          | Format                  | Example                        |
|---------------|--------------------------|--------------------------------|
| Private       | `_lowerCamelCase`        | `_myVariable`                  |
| Serialized    | `[SerializeField]` + private | `[SerializeField] private int _count = 10;` |
| Public        | `lowerCamelCase`         | `public Object myVariable;`    |
| Readonly      | `lowerCamelCase`         | `public readonly int myValue;` |
| Constant      | `UPPER_SNAKE_CASE`       | `public const int MAX_COUNT = 100;` |
| Internal      | `i_lowerCamelCase`       | `internal int i_index;`        |
| Protected     | `p_lowerCamelCase`       | `protected float p_speed;`     |
| Temporary     | `lowerCamelCase`         | `int tempValue = 1;`           |
| Temporary Const | `UPPER_SNAKE_CASE`     | `const int TEMP_VALUE = 10;`   |

#### Lists
```csharp
private List<GameObject> _exampleList = new();
```

#### Properties
```csharp
/// <summary>
/// Property description.
/// </summary>
public int ExampleInt
{
    get => _exampleInt;
    set => _exampleInt = value < 0 ? 0 : value;
}
```

---

### **If Statements**
```csharp
if (_flag)
    DoSomething();
else
    DoSomethingElse();

if (_flag)
{
    DoSomething();
}
else
{
    DoSomethingElse();
    LogAction();
}
```

---

### **For Loops**

```csharp
for (int i = 0; i < _items.Count; i++)
    ProcessItem(_items[i]);

foreach (var item in _items)
    ProcessItem(item);

foreach (var item in _items)
{
    ProcessItem(item);
    LogItem(item);
}
```

---

### **Events**

```csharp
/// <summary>
/// Called when something happens.
/// </summary>
public Action OnSomethingHappened;

/// <summary>
/// Called when an amount changes.
/// </summary>
public UnityEvent<int> OnAmountChanged;
```

---

### **Summary Comments**

```csharp
/// <summary>
/// Summary line.
/// </summary>
public class Example { }
```

---

### **Structs**

```csharp
/// <summary>
/// Struct description.
/// </summary>
public struct ExampleStruct
{
    public double x;
    public double y;
}
```

---

### **Enums**

```csharp
/// <summary>
/// Enum description.
/// </summary>
public enum ExampleEnum
{
    FirstValue,
    SecondValue
}
```
