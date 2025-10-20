# 🎬 App Splash

Aplicativo Android simples desenvolvido em **Java + XML** no **Android Studio**, que demonstra a implementação de uma tela de introdução (Splash Screen) com transição para a tela principal.  
Projeto criado como parte dos estudos de **desenvolvimento mobile nativo** e para praticar animações e navegação entre telas no Android.

---

## 🧠 Sobre o Projeto

O **App Splash** exibe uma tela inicial com o logo do aplicativo por alguns segundos antes de redirecionar automaticamente para a tela principal.  
O objetivo é demonstrar como implementar uma tela de introdução com animação no início do aplicativo.

---

## 🛠️ Tecnologias Utilizadas

| Categoria         | Ferramenta                         |
|-------------------|------------------------------------|
| IDE               | Android Studio                     |
| Linguagem         | Java                               |
| Layouts           | XML                                |
| Versão mínima Android | API 21 (Android 5.0)             |
| Estrutura de UI   | ConstraintLayout / LinearLayout    |

---

## 📱 Estrutura do Projeto

```
app/
 ├── java/
 │    └── br/ulbra/appSplash/
 │         └── SplashActivity.java
 │         └── MainActivity.java
 ├── res/
 │    ├── layout/
 │    │     └── activity_splash.xml
 │    │     └── activity_main.xml
 │    ├── drawable/
 │    │     └── logo.png
 │    └── values/
 │          └── strings.xml
 └── AndroidManifest.xml
```

---

## 🎬 Lógica da Splash Screen

```java
new Handler().postDelayed(() -> {
    Intent intent = new Intent(SplashActivity.this, MainActivity.class);
    startActivity(intent);
    finish();
}, 3000); // 3 segundos de delay
```

---

## 🏗️ Funcionalidades Implementadas

✅ Tela de introdução com logo do aplicativo  
✅ Transição automática para a tela principal após alguns segundos  
✅ Interface simples e funcional  
✅ Código comentado para entendimento  

---

## 💡 Possíveis Melhorias

- Adicionar animações de entrada e saída na tela de splash  
- Implementar tela de boas-vindas com informações sobre o aplicativo  
- Adicionar música ou efeitos sonoros durante a tela de introdução  
- Implementar verificação de atualizações antes de redirecionar para a tela principal  
- Criar temas escuro e claro para a interface  

---

## 👩‍💻 Autor

**Nome:** *Laerte Ferraz da Silva Júnior*  
**Instituição:** *Curso Técnico em Informática – Escola Ulbra São Lucas*  
**Disciplina:** *Desenvolvimento Mobile Android*  
**Professor:** *Jeferson Leon*  

---

## 📚 Licença

Projeto desenvolvido para fins **educacionais**.  
Livre para uso e modificação, desde que mantidos os créditos ao autor.

---

> “A melhor forma de aprender é construindo. Então... bora codar!”
