1. **What is the difference between `@Controller` and `@RestController`**
    1. There is no difference.
    2. The `@RestController`is a helper annotation which applies the `@ResponseBody`annotation. The `@ResponseBody` annotation instructs Spring to serialize the body into JSON.  (correct)
    3. The `@RestController` annotation is used to reflect the intent of the controller.
2. **What is the default library used by Spring to convert Java objects into JSON?**
    1. Jackson (correct)
    2. GSON
    3. json-simple
    4. Flexjson
    5. Spring does not use a library

3. How do you extract a URL Path Parameter from a request?

1. Just add the variable to the method. Like `public String myGetMethod(String pathParam)`.
2. Use the annotation `@PathVariable`. Like `public String myGetMethod(@PathVariable String pathParam)` .
3. Map the parameter in the `RequestMapping`. 
    
    Like: `@RequestMapping(value = "/api/pathParam")`
    
    Like: `public String myGetMethod(String pathParam)`
    
4. Map the parameter in the `RequestMapping`, and use the `@PathVariable` annotation.
    
    Like: `@RequestMapping(value = "/api/{pathParam}")`
    
    Like: `public String myGetMethod(@PathVariable String pathParam)`
    
    OR
    
    Like: `@RequestMapping(value = "/api/{pathParam}")`
    
    Like: `public String myGetMethod(@PathVariable("pathParam") String pathParam)`
    
1. **Given the url path of /api/customer how to you map a DELETE request to a specific controller method?**
    1. Use `@RequestMapping(value = "/api/customer", method = RequestMethod.DELETE)` on the desired method.
    2. Can be done by convention, by starting the method name with ‘delete’. Spring will use reflection to determine the proper method to use.
    3. Use `@RequestMapping(value = "/api/customer", method = RequestMethod.DELETE)` on the desired method. 
        
        OR
        
        Use `@DeleteMapping(value = "/api/customer")` 
        
2. What does the `@Slf4j`annotation do?
    1. Makes the class serializable.
    2. Creates default constructors for the class.
    3. Uses Project Lombok to inject a SLF4J logger into the class (correct)

---

# Quiz 3: Spring MVC REST Quiz

## 1. Qual é a diferença entre `@Controller` e `@RestController`?

1. Não há diferença.
2. A anotação `@RestController` é uma anotação composta (*helper annotation*) que aplica automaticamente a anotação `@ResponseBody`. A anotação `@ResponseBody` instrui o Spring a serializar o corpo da resposta em JSON. (**correta**)
3. A anotação `@RestController` é utilizada apenas para refletir a intenção do controller.

---

## 2. Qual é a biblioteca padrão utilizada pelo Spring para converter objetos Java em JSON?

1. Jackson (**correta**)
2. GSON
3. json-simple
4. Flexjson
5. O Spring não utiliza biblioteca para essa finalidade

---

## 3. Como extrair um parâmetro de caminho (URL Path Parameter) de uma requisição?

1. Basta adicionar a variável ao método, por exemplo:
    
    `public String myGetMethod(String pathParam)`
    
2. Utilizar a anotação `@PathVariable`, por exemplo:
    
    `public String myGetMethod(@PathVariable String pathParam)`
    
3. Mapear o parâmetro diretamente no `@RequestMapping`, por exemplo:
    
    ```java
    @RequestMapping(value = "/api/pathParam")
    public String myGetMethod(String pathParam)
    ```
    
4. Mapear o parâmetro no `@RequestMapping` e utilizar a anotação `@PathVariable`, por exemplo:
    
    ```java
    @RequestMapping(value = "/api/{pathParam}")
    public String myGetMethod(@PathVariable String pathParam)
    ```
    
    OU
    
    ```java
    @RequestMapping(value = "/api/{pathParam}")
    public String myGetMethod(@PathVariable("pathParam") String pathParam)
    ```
    

---

## 4. Dado o caminho de URL `/api/customer`, como mapear uma requisição DELETE para um método específico do controller?

1. Utilizar
    
    ```java
    @RequestMapping(value = "/api/customer", method = RequestMethod.DELETE)
    ```
    
    no método desejado.
    
2. Pode ser feito por convenção, iniciando o nome do método com “delete”. O Spring utilizará reflexão (*reflection*) para determinar o método adequado.
3. Utilizar
    
    ```java
    @RequestMapping(value = "/api/customer", method = RequestMethod.DELETE)
    ```
    
    no método desejado
    
    OU
    
    Utilizar
    
    ```java
    @DeleteMapping(value = "/api/customer")
    ```
    

---

## 5. O que a anotação `@Slf4j` faz?

1. Torna a classe serializável.
2. Cria construtores padrão para a classe.
3. Utiliza o Project Lombok para injetar automaticamente um logger SLF4J na classe. (**correta**)

---

## Respostas corretas

1. b
2. a
3. d
4. c
5. c