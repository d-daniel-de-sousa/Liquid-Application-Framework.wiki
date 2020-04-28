CollectionTools class encapsulate former methods from the abstract class LightCache.
Located at Liquid.OnRuntime/Utils/CollectionTools.cs and it implements:

        /// <summary>
        /// Convert object to ByteArray
        /// </summary>
        /// <typeparam name="T">Type of object</typeparam>
        /// <param name="obj">object</param>
        /// <returns>Array of byte</returns>
* public static byte[] ToByteArray(object obj)

        /// <summary>
        /// Convert Array of byte to object
        /// </summary>
        /// <typeparam name="T">Type of object</typeparam>
        /// <param name="data">Array of byte</param>
        /// <returns>object</returns>
*  public static T FromByteArray<T>(byte[] data)
 