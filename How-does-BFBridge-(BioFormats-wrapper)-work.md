BFBridge is a Java wrapper calling BioFormats functions. The C code interacts with the Java wrapper and the Python code interacts with the C wrapper.

# Java and C

The C code uses Java JNI to interact with the wrapper. Five webpages of documentation for JNI are available at https://docs.oracle.com/en/java/javase/20/docs/specs/jni/. The fifth webpage ["invocation.html"](https://docs.oracle.com/en/java/javase/20/docs/specs/jni/invocation.html) gives an example of making a JVM and other JVM-related functions. The fourth webpage ["functions.html"](https://docs.oracle.com/en/java/javase/20/docs/specs/jni/functions.html) describes how to call Java functions and make objects.

The instances of the BFBridge class (org.camicroscope.BFBridge) represent file readers. A file reader keeps a single file open, but note: for multi-file formats, the internal reader will also open the other required files, so for any set of multifiles, it does not matter which of them is chose. Opening multiple independent files requires multiple BFBridge instances, but these instances may be reused after we're done with a file.

The wrapper is intended to expose all of BioFormats in a format-unspecific way. Metadata is accessible through `BFDumpOMEXMLMetadata`, which the Python package ome-types can read.

C code should first start a JVM with `bfbridge_make_vm`. A process can keep only one JVM alive and due to JVM restrictions, after the JVM is freed with `bfbridge_free_vm`, it can no longer be restarted for the current process.

C code should then attach the current thread with `bfbridge_make_thread`. It hasn't been tested to call this multiple times in a single thread as it calls FindClass which may invalidate previous thread structures. Hence it's safer to consider previous results of bfbridge_make_thread as expired if it's been called once more. To test this, `bfbridge_base` and method ids need to be compared after calling it multiple times in a thread. If they're different, the older ones might not work.

C code should then call bfbridge_make_instance to make new readers. This should be passed a communication buffer which will be used for two-way communication.

The shared buffer is used, for example, by `bf_open_bytes`, which returns the number of bytes to be read from it. Another example is: `bf_open` expects filename there. `bfbridge_basiclib.h` documents to what extent these are handled internally.

## Error handling

```c
if (BFENVAV(env, ExceptionCheck) == 1)
    {
        BFENVAV(env, ExceptionDescribe);
    }
```

can be used to print any exception Java code raises. However BFBridge functions in Java don't raise exceptions but catch them. They return negative number for error codes, usually `-1` for any exception but some of them return other negative numbers for specific exceptions. (`BFOpenBytes` returns -2 on buffer overflow)

Just after a BFBridge function returns a negative value, `bf_get_error_convenience` may be used to retrieve an error message. This is different from a JVM error.

For JVM errors, which are fatal and result in detailed heap and stack description for multiple threads, please see the [debugging section in README.md](https://github.com/camicroscope/BFBridge/blob/master/README.md#debugging)

## Classpath and cachedir

The cachedir is a directory where BioFormats will cache the readers for files so that opening them the next time will be faster. It should be replaced after updating Java, which is equivalent to the recompiling of the Dockerfile after updating the Java install link, so no action is necessary.

Please see `https://github.com/camicroscope/image-decoders/wiki/Current-structure-used-in-caMicroscope-Dockerfiles` for "classpath".

# Python

Requires the environment variables `BFBRIDGE_CLASSPATH` and `BFBRIDGE_CACHEDIR` to be set. (To improve this, we should add args for these and try the env variables only if these args are none).

The Python class `BFBridgeThread` can be reinstantiated in the same thread (but reusing it is more efficient) and it handles reference counting so that if one instance is deleted, the thread is not detached until the other instances in the same thread are all detached.

One thing to note is that `BFBridgeInstance` methods that return a number will pass on the negative number if that was what they received instead of raising an exception.