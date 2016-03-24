This library,  [also available via Nuget](https://www.nuget.org/packages/Gramma.Serialization/), provides the `FastBinaryFormatter` class, an [`IFormatter`](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.iformatter(v=vs.100).aspx) implementation as a replacement for the standard  BinaryFormatter for serialization purposes. It has the following features:

1. It has a higher upper limit for the number of objects being serialized. The standard BinaryFormatter  [has a limit of ~13.2 million objects](https://connect.microsoft.com/VisualStudio/feedback/details/303278/binary-serialization-fails-for-moderately-large-object-graphs). The FastBinaryFormatter limits 2^31 reference-type instances and poses no limits to value-type instances. 
2. It runs faster and is less memory-demanding, especially during deserialization. 
3. Serialization streams typically have smaller size compared to the ones produced by BinaryFormatter and they are not compatible. 
4. Serialization streams are portable between 32 bit and 64 bit applications. 
5. Relies on the standards. As a consequence, existing serializable classes, like those in the .NET base class library, need no change. Specifically, it supports: 
  * [`SerializableAttribute`](http://msdn.microsoft.com/en-us/library/system.serializableattribute(v=vs.100).aspx)
  * [`NonSerializedAttribute`](http://msdn.microsoft.com/en-us/library/system.nonserializedattribute(v=vs.100).aspx)
  * [`OptionalFieldAttribute`](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.optionalfieldattribute(v=vs.100).aspx) 
  * [`OnSerializingAttribute`](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.onserializingattribute(v=vs.100).aspx)
  * [`OnSerializedAttribute`](http://msdn.microsoft.com/en-us/library/system.runtime.serialization.onserializedattribute(v=vs.100).aspx)
  * OnDeserializingAttribute 
  * OnDeserializedAttribute 
  * ISerializable 
  * IDeserializationCallback 
  * IObjectReference 
  * ISerializationSurrogate 
