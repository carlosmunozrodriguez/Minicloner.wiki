#Proposed API

    namespace Minicloner
    {
        public interface ICloner
        {
            T Clone<T>(T source);
        }
    }

#Usage

    ICloner cloner = new Minicloner.Cloner();
    var sourceObject = ...; // any object goes here
    var clonedObject = Minicloner.Clone(sourceObject);
    