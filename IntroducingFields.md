# Introducing fields

Fields introduction is the ability to add fields to target type.  
You declare them this way:
```csharp
public class ADummyIntroductionAdvice : Attribute, IMethodAdvice
{
    public IntroducedField<int> MyProperty { get; set; }

    public void Advise(MethodAdviceContext context)
    {
        // accesses the property
        ++MyProperty[context];
        context.Proceed();
    }
}
```
You can also introduce static fields (right, I'm not sure when writing those lines that it is very useful):

```csharp
public class ADummyStaticIntroductionAdvice : Attribute, IMethodAdvice
{
    public static IntroducedField<int> MyStaticProperty { get; set; }

    public void Advise(MethodAdviceContext context)
    {
        // accesses the static property
        ++MyStaticProperty[null];
        context.Proceed();
    }
}
```
