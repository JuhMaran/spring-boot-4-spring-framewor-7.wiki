### 1. What does the S in SOLID stand for?

1. Singleton. You should use Singletons for Dependency Injection. ❌
    
    > Singleton é um **padrão de projeto**, não um princípio do SOLID.
   
2. Single Responsibility Principle - Every Class should have a single responsibility. ✅
    
    > O **S** do acrônimo **SOLID** significa **Single Responsibility Principle (SRP)**.
    **Cada classe deve ter uma única responsabilidade**, ou seja, **um único motivo para mudar.**
     
3. Serializable - You should always make your classes serializable. ❌
    
    > Serialização não tem relação com os princípios SOLID.
    
### 2. What is the Liskov Substitution Principle?

1. You should be able to substitute any type, at anytime. ❌
    
    > *A substituição não é “qualquer tipo”, é **subtipos compatíveis**.*
    
2. Basic Object Test - “Is a”? ie a dog “is a” animal. ❌
    
    > *Parcialmente relacionado, mas **insuficiente**.
    O teste “is-a” **não garante** LSP (ex.: herança mal feita quebra LSP).*
    
3. Objects in a program would be replaceable with instances of their subtypes WITHOUT altering the correctness of the program. ✅
    
    > O **Liskov Substitution Principle (LSP)** afirma que:
    *Objetos de uma classe base devem poder ser substituídos por objetos de suas subclasses sem alterar o comportamento correto do programa.*
    
4. There is no such thing as the Liskov Substitution Principle ❌
    
    > *Falsa*
   
### 3. Can you perform Dependency Injection on public properties?

1. Yes, but this is not considered a best practice. ✅
    
    > *No Spring, **é possível sim fazer Dependency Injection em propriedades públicas** (field injection), por exemplo usando `@Autowired`.*
 
    > *Correct - you can do this, but also should avoid this.*
     
2. Yes, this is the preferred way of performing Dependency Injection. ❌
    
    > *O **preferred** é **constructor injection**.*
    
3. No, Spring will prevent you from doing this. ❌
    
    > *Spring permite, apenas **não recomenda**.*
   

### 4. Can you use Spring to perform Dependency Injection on a private property?

1. No, private properties are private and cannot be accessed outside the class. ❌
    
    > *Errado — o Spring usa **reflection**, então o modificador `private` não impede a injeção.*
    
2. Yes, by using a special Spring Annotation to override the private property. ❌
    
    > *Errado — não existe anotação “especial” para override de `private`. O mecanismo é reflection.*
    
3. Yes, Spring will use reflection to inject the property. However this should be avoided, as it slower and makes unit testing difficult. ✅
    
    > *Sim, o Spring **consegue injetar dependências em propriedades privadas** usando **reflection** (por exemplo, com `@Autowired` em fields privados).*
   

### 5. What is considered the best way to perform Dependency Injection?

1. You should use public properties and hard types. Avoid using interfaces. ❌
    
    > public properties + hard types
    Quebra encapsulamento e o princípio de inversão de dependência.
    
2. You should use setters whenever possible. This is preferred over using public properties, or constructors. ❌
    
    > Setter injection é válido, mas **não é a melhor prática**.
    
3. Use a constructor when possible, but provide a setter so the injected value can be changed at run time. ❌
    
    > constructor + setter para mudar em runtime
    Isso vai contra imutabilidade e clareza das dependências.
    
4. Ideal is to inject against an interface type, which is private / final, and initialized via the constructor. ✅
    
    > A **melhor prática para Dependency Injection (especialmente no Spring)** é:
    > 
    > - **Injetar via construtor**
    > - **Depender de interfaces, não de implementações**
    > - Tornar a dependência **`private`**
    > - Preferencialmente **`final`**, garantindo imutabilidade
5. Use private properties with interfaces. By using private properties, the value cannot be changed at runtime. ❌
    
    > Alternativa errada, por estar incompleta.
     

### 6. What is Inversion of Control?

1. There is no such thing. This is a made up term. ❌
    
    > IoC é um conceito bem definido e fundamental em frameworks modernos.
     
2. Inversion of Control allows the framework to compose your application at runtime. ✅
    
    > **Inversion of Control (IoC)** significa que **o controle da criação, configuração e ciclo de vida dos objetos é transferido da aplicação para o framework** (no caso, o Spring).
    
3. Inversion of Control allows your application to select runtime options. ❌
    
    > Isso descreve configuração condicional, não IoC.
    

### 7. What is a Primary Bean?

1. When there is more thean one bean of a given type, the primary bean will be injected, unless specified otherwise. ✅
    > Um **Primary Bean** no Spring é usado para **resolver ambiguidades** quando **há mais de um bean do mesmo tipo** no contexto.
    Se nenhum `@Qualifier` for especificado, o Spring injeta automaticamente o bean marcado como `@Primary`.
2. All beans are by default, “Primary”. ❌
    > Apenas beans explicitamente anotados com `@Primary` têm esse comportamento.
3. There is no such thing as a primary bean. ❌
    > O conceito existe e é amplamente usado no Spring.

### 8. Why would you use a Spring Profile?

1. Spring Profiles allows you to compose the behavior and properties of your application. ✅  
    > **Spring Profiles** servem para **controlar quais beans, configurações e propriedades ficam ativos em determinado contexto** (como `dev`, `test`, `prod`).
    > Isso permite **compor o comportamento da aplicação conforme o ambiente**
2. Spring Profiles allow you to control the console output and are rarely used. ❌    
    > Spring Profiles são **muito usados** e **não têm relação com saída de console**.