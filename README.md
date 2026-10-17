# App Curso Kotlin

Aplicativo Android desenvolvido em Kotlin para servir como material didático em aulas de desenvolvimento mobile. O projeto aborda conceitos fundamentais de Android Studio, layouts, Activity, `edge-to-edge`, `WindowInsets` e configuração inicial de um app Android.

## Objetivo da aula

Este projeto foi criado para ajudar estudantes a compreender:

- a estrutura básica de um app Android;
- a relação entre `MainActivity.kt` e `activity_main.xml`;
- como criar e ajustar interfaces visuais;
- o uso de `WindowInsetsCompat` para respeitar as barras do sistema;
- como executar um projeto em emulador/dispositivo Android;
- como usar o projeto como base para exercícios práticos em sala de aula.

## Tecnologias utilizadas

- Kotlin
- Android SDK
- AndroidX
- AppCompat
- Material Components
- ViewCompat / WindowInsetsCompat

## Estrutura do projeto

```text
app-curso-kotlin/
├── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── settings.gradle.kts
├── gradle/
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/
        ├── androidTest/
        ├── main/
        │   ├── AndroidManifest.xml
        │   ├── java/
        │   │   └── br/gov/sp/relativelayoutcursos/
        │   │       └── MainActivity.kt
        │   └── res/
        │       ├── drawable/
        │       ├── layout/
        │       ├── mipmap*/
        │       ├── values/
        │       └── xml/
        └── test/
```

## Requisitos

Antes de iniciar, é necessário ter instalado:

- Android Studio
- JDK 11
- Android SDK
- Emulador Android (AVD) ou dispositivo físico com depuração habilitada

## Configuração do projeto

O projeto já está configurado com as versões básicas do Android:

- `compileSdk = 35`
- `targetSdk = 35`
- `minSdk = 24`
- `jvmTarget = "11"`

Essas configurações podem ser verificadas em:

- `app/build.gradle.kts`

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/faurizel-mobile/app-curso-kotlin.git
cd app-curso-kotlin
```

### 2. Abrir no Android Studio

- Abra o Android Studio
- Clique em `File -> Open`
- Selecione a pasta do projeto
- Aguarde o Gradle sincronizar

### 3. Verificar SDK

- Confirme que o SDK Android está configurado corretamente
- Se necessário, configure o JDK 11 no projeto

### 4. Executar no emulador ou dispositivo

- Selecione um emulador configurado
- Ou conecte um dispositivo Android com USB e habilite depuração
- Clique em `Run -> app`

### 5. Compilar via terminal

```bash
./gradlew assembleDebug
```

### 6. Instalar em dispositivo conectado

```bash
./gradlew installDebug
```

## Arquivos principais

### `MainActivity.kt`

Arquivo responsável por iniciar a tela principal da aplicação.

```kotlin
package br.gov.sp.relativelayoutcursos

import android.os.Bundle
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContentView(R.layout.activity_main)
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
            insets
        }
    }
}
```

Esse trecho faz o seguinte:

- `enableEdgeToEdge()`: permite que a app utilize a área inteira da tela;
- `setContentView(...)`: carrega o layout da tela;
- `ViewCompat.setOnApplyWindowInsetsListener(...)`: ajusta o conteúdo para não ficar embaixo das barras do sistema.

### `activity_main.xml`

Arquivo de layout responsável pela interface visual da aplicação.

O arquivo pode ser encontrado em:

```text
app/src/main/res/layout/activity_main.xml
```

Esse arquivo define a tela principal e pode ser alterado para incluir textos, botões, imagens e outros componentes visuais.

## Como usar em aula (passo a passo)

### Passo 1 — Introduzir o projeto

Explique aos alunos que o projeto é um exemplo simples de criação de uma tela Android com Kotlin.

Destaque:

- a aplicação é composta por uma `Activity`;
- os layouts ficam em `res/layout`;
- a atividade instancia o layout pelo método `setContentView()`.

### Passo 2 — Mostrar a estrutura do projeto

Abra a pasta `app/src/main` e mostre:

- `java` → código Kotlin;
- `res` → recursos visuais e layouts;
- `AndroidManifest.xml` → configuração da app.

### Passo 3 — Explicar a `MainActivity`

Explique cada parte do código:

1. `super.onCreate(savedInstanceState)`
2. `enableEdgeToEdge()`
3. `setContentView(R.layout.activity_main)`
4. Listener de `WindowInsets` para aplicar padding

### Passo 4 — Demonstrar o comportamento em execução

- Execute o app no emulador
- Mostre como o conteúdo se ajusta ao espaço seguro da tela
- Explique a importância de não sobrepor elementos da interface com a status bar ou navigation bar

### Passo 5 — Trabalhar com o layout XML

Abra o arquivo de layout e explique:

- como elementos visuais são organizados;
- a ideia de IDs (`@+id/main`);
- como o código Kotlin referencia o layout por meio de `R.id.main` e `R.layout.activity_main`.

### Passo 6 — Atividade prática guiada

Sugestão de atividade para a turma:

1. Adicionar um `TextView` com título;
2. Adicionar um `Button` abaixo do texto;
3. Alterar a cor de fundo da tela;
4. Rodar o app novamente e observar o resultado;
5. Ajustar o layout de forma que o conteúdo não fique coberto pelas barras do sistema.

### Passo 7 — Feedback e discussão

Perguntas úteis para a conversa em aula:

- O que acontece se removermos o `padding` aplicado via `WindowInsets`?
- Por que o app precisa respeitar a área segura da tela?
- Qual a diferença de usar `RelativeLayout` e `ConstraintLayout`?

## Exercícios sugeridos

- Criar uma segunda tela e navegar entre elas usando `Intent`;
- Adicionar um botão para alterar o texto de um `TextView`;
- Usar `ViewBinding` para substituir `findViewById`;
- Criar uma tela com múltiplos elementos visuais para praticar posicionamento;
- Implementar um `EditText` com ajuste de teclado usando `WindowInsets`.

## Dicas para professores

- A aplicação funciona bem como introdução ao desenvolvimento Android para alunos iniciantes.
- Pode ser usada como base para exercícios de layout e de UI.
- É uma boa opção para demonstrar a diferença entre uma tela “padrão” e uma tela em “edge-to-edge”.

## Observações finais

Este repositório foi pensado como material acadêmico e de estudo, com foco em aprendizagem prática. Ele pode ser usado como base para aulas de programação mobile, introdução ao Android e desenvolvimento de interfaces.

## Repositório

https://github.com/faurizel-mobile/app-curso-kotlin

---

Se quiser, também posso criar uma versão do README com foco em:

- apresentação mais formal para aula;
- versão curta para GitHub;
- roteiro de 3 aulas em slides;
- checklist de atividades práticas para alunos.
