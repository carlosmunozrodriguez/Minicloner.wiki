#Proposed API

```C#
namespace Minicloner
{
    public interface ICloner
    {
        T Clone<T>(T source);
    }
}
```
#Usage

```C#
    ICloner cloner = new Minicloner.Cloner();
    var sourceObject = ...; // any object goes here
    var clonedObject = Minicloner.Clone(sourceObject);
```
    