<!-- WIKIDOC PDFONLY
<h2>###_WIKIDOC_TITLE_###</h2>
WIKIDOC PDFONLY -->

### Basics

KernelHaven uses annotations to enable [Eclipse' static null analysis](https://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Ftasks%2Ftask-using_null_annotations.htm). This static analysis helps to find the following class of bugs:
```Java
Object o = null;
if (Math.random() >= 0.5) {
    o = new Object();
}
System.out.println(o.toString()); // randomly throws NullPointerExceptions
```

Eclipse can catch this simple example even without any additional annotations (since everything is local in the same method). However, when multiple methods come into play, this is not as trivial:
```Java
Object createObject() {
    Object o = null;
    if (Math.random() >= 0.5) {
        o = new Object();
    }
    return o;
}

void main() {
    System.out.println(createObject().toString()); // randomly throws NullPointerExceptions
}
```

To tell Eclipse whether a method can return null or not, the annotations `net.ssehub.kernel_haven.util.null_checks.NonNull` and `net.ssehub.kernel_haven.util.null_checks.Nullable` can be used:
```Java
@Nullable Object createObject() {
    Object o = null;
    if (Math.random() >= 0.5) {
        o = new Object();
    }
    return o;
}

void main() {
    System.out.println(createObject().toString()); // now Eclipse displays a warning,
                                                   // since we access a @Nullable reference without any checks

    // Warning fixed:
    Object o = createObject();
    if (o != null) {
        System.out.println(o.toString());
    }
}
```

The same annotations can be used for parameters. For instance, the following method requires a parameter that is not `null`:
```Java
void doSomething(@NonNull String param) {
      System.out.println(param.length());
}

void main() {
    doSomething(null); // this will display a warning

    String s = null;
    if (Math.random() >= 0.5) {
        s = "";
    }
    doSomething(s); // this will display a warning

    if (s != null) {
        doSomething(s); // this is ok
    }
}
```

The annotations can be added to any type use, e.g. return types, parameter types, attributes, local variables. They are automatically inherited, although it is recommended to repeat them in the overwriting method.

### Arrays

In arrays, we need to differentiate between the reference to the array, and the stored objects in the array:
```Java
Object[] array1 = null; // reference to array is null
Object[] array2 = { new Object(), null, new Object() }; // array is not null, but content is
Object[] array3 = { new Object(), new Object() }; // array and content are both not null
```

Because of this, the null annotations can be added in two places:
* Before the type declares whether the content can be `null`
* Before the brackets declares whether the array reference can be `null`
```Java
@NonNull Object @Nullable [] array1 = null; // reference to array is null, content (would be) not null
@Nullable Object @NonNull [] array2 = { new Object(), null, new Object() }; // array is not null, but content is
@NonNull Object @NonNull [] array3 = { new Object(), new Object() }; // array and content are both not null
```

### Generics

Consider the following class:
```Java
public class Wallet<T> {

    private T t;

    public Wallet(T t) {
        this.t = t;
    }
    
    public void setT(T t) {
        this.t = t;
    }
    
    public T getT() {
        return t;
    }
    
}
```

It does not specify any null annotations. However, this can still be specified in the generic declaration:
```Java
Wallet<@NonNull String> wallet = new Wallet<>("");
wallet.set(null); // warning, only @NonNull Strings are allowed
System.out.println(wallet.get().toString()); // no warning, get() is guaranteed to not return null
```

### Corner Cases

The static analysis is not perfect, and sometimes warnings are displayed in places where you are absolutely sure that your code is correct. For instance, used third party libraries do not have these annotations (most importantly, the Java Standard Library does not have them). The following code will produce a warning:
```Java
@NonNull String s = "Hello World";
s = s.substring(0, 5); // displays a warning, that substring() may return null
```

`String.substring()` can never return `null`, but Eclipse does not know this, because the method is not annotated. For this reason, the class `net.ssehub.kernel_haven.util.null_checks.NullHelpers` contains static helper methods:
```Java
import static net.ssehub.kernel_haven.util.null_checks.NullHelpers.notNull;
/* ... */
@NonNull String s = "Hello World";
s = notNull(s.substring(0, 5)); // no warning
```

The `notNull()` method returns the same value that is passed to it, but with a @NonNull annotation. This fixes the warning. However, this should only be used if you are 100% sure that the value can never ever be `null`. If this method is used too much, then the static analysis is useless.

`notNull()` should be used as close to the "root cause" (the method call that requires it) as possible:
```Java
@NonNull String create() {
    String s = "Hello World";
    if (Math.random() >= 0.5) {
        s = notNull(s.substring(0, 5)); // used directly around the offending method call
    }
    return s; // do not use notNull() here, where Eclipse would display the warning
}
```

If in this example the `notNull()` call would be in the `return s` line, then other potential null errors would not be caught by the static analysis.

### Enabling Static Analysis

To enable the static analysis in an Eclipse project, open `.settings/org.eclipse.jdt.core.prefs` and add the following lines:
```ini
org.eclipse.jdt.core.compiler.annotation.inheritNullAnnotations = enabled
org.eclipse.jdt.core.compiler.annotation.missingNonNullByDefaultAnnotation = ignore
org.eclipse.jdt.core.compiler.annotation.nonnull = net.ssehub.kernel_haven.util.null_checks.NonNull
org.eclipse.jdt.core.compiler.annotation.nonnull.secondary = 
org.eclipse.jdt.core.compiler.annotation.nonnullbydefault = net.ssehub.kernel_haven.util.null_checks.NonNullByDefault
org.eclipse.jdt.core.compiler.annotation.nonnullbydefault.secondary = 
org.eclipse.jdt.core.compiler.annotation.nullable = net.ssehub.kernel_haven.util.null_checks.Nullable
org.eclipse.jdt.core.compiler.annotation.nullable.secondary = 
org.eclipse.jdt.core.compiler.annotation.nullanalysis = enabled
org.eclipse.jdt.core.compiler.problem.includeNullInfoFromAsserts = disabled
org.eclipse.jdt.core.compiler.problem.nonnullParameterAnnotationDropped = info
org.eclipse.jdt.core.compiler.problem.nonnullTypeVariableFromLegacyInvocation = info
org.eclipse.jdt.core.compiler.problem.nullAnnotationInferenceConflict = info
org.eclipse.jdt.core.compiler.problem.nullReference = error
org.eclipse.jdt.core.compiler.problem.nullSpecViolation = warning
org.eclipse.jdt.core.compiler.problem.nullUncheckedConversion = info
org.eclipse.jdt.core.compiler.problem.pessimisticNullAnalysisForFreeTypeVariables = ignore
org.eclipse.jdt.core.compiler.problem.potentialNullReference = info
org.eclipse.jdt.core.compiler.problem.redundantNullAnnotation = info
org.eclipse.jdt.core.compiler.problem.redundantNullCheck = info
org.eclipse.jdt.core.compiler.problem.syntacticNullAnalysisForFields = enabled
```

After a rebuild (Project -> Clean...) the warnings should be displayed in the "Info" level in Eclipse.