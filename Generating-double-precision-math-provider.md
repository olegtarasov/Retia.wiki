Right now double-precision support is somewhat hacky. Due to .NET generic types restrictions it's not possible to write template code once and use it for both single and double precision modes. This is done quite easily with C++ templates, but generics in .NET work differently and in many cases you need to write dedicated implementations for `float` and `double` types even though implementations are in fact identical. 

To minimize probability of implementation errors, all the code that has different implementations for `float` and `double` is placed into `Retia.Mathematics.MathProviderBase<T>`. There is one inherited class, `MathProviderImpl` which defines data type alias like this:

    using Float = System.Single;

And then uses this alias where applicable. It also imports some native code functions and overrides entry points (note the “S” suffix for single-precision functions). `MathProviderImpl` compiles into single-precision math provider.

There is also a `MathProviderImplD.tt` which is a T4 transformation template. It reads `MathProviderImpl.cs` source code and does two things:

* Replaces `Float` alias with `System.Double` so that all the code that uses the alias would now work with double precision.
* Replaces “S” suffix with “D” in native method imports.

Then the template produces `MathProviderImplD.cs` which is compiled into double-precision math provider.

This hacky approach allows us to write math provider code only once for single-precision and then generate double-precision provider eliminating possibility of copy-paste errors. But this template doesn't run automatically, so you should always run it after changing anything in `MathProviderImpl`:

![](https://github.com/total-world-domination/Retia/raw/master/docs/images/doubleMathProvider.png)