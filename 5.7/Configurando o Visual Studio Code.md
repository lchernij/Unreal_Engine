# Configurando o Visual Studio Code

## Passos

### Instalando o VS Code e extensões necessárias

- Crie um projeto C++ na Unreal.
- Baixe e instale o [VS Code](https://code.visualstudio.com/).
- Adicione as extensões:
  - [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
  - [C#](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)
- É necessário configurar o VS Code como IDE padrão no Unreal Editor:
  - `Edit > Editor Preferences > General > Source Code`
<img width="881" height="440" alt="default_ide" src="https://github.com/user-attachments/assets/458d6b12-86ff-4fdf-b945-63a000cc45d4" />

- É necessário gerar o `VS Code Workspace` em `Tools > Refresh Visual Studio Code Project`.
<img width="501" height="114" alt="refreshvscode" src="https://github.com/user-attachments/assets/4764718f-9856-41cd-9124-8a566fc03515" />

- Outra forma de gerar é pelo arquivo `.uproject`, clicando com o botão direito e escolhendo `Generate Project Files`.

### Instalando ferramentas de compilação

- Instale as ferramentas de compilação [Microsoft Visual C++ (MSVC) compiler toolset](https://visualstudio.microsoft.com/pt-br/downloads/).
  - Desça até a seção `Todos os Downloads`.
<img width="895" height="698" alt="image" src="https://github.com/user-attachments/assets/291bcd4e-9e90-40f1-90cf-9b7deacb4657" />

### Configurando o IntelliSense

- Abra o arquivo `.vscode/c_cpp_properties.json`.
<img width="357" height="351" alt="cpp_props_json" src="https://github.com/user-attachments/assets/91249252-f67a-4a35-87c2-29f77ec9f31a" />

- Inclua o seguinte trecho:
```json
"includePath": [ 
    "${workspaceFolder}\\Intermediate\\**", 
    "${workspaceFolder}\\Plugins\\**", 
    "${workspaceFolder}\\Source\\**" 
],
"defines": [ 
    "UNICODE", 
    "_UNICODE", 
    "__UNREAL__", 
    "UBT_COMPILED_PLATFORM=Windows", 
    "WITH_ENGINE=1", 
    "WITH_UNREAL_DEVELOPER_TOOLS=1", 
    "WITH_APPLICATION_CORE=1", 
    "WITH_COREUOBJECT=1"
] 
```
- Ficando assim:
```json
{
    "configurations": [ 
        { 
            "name": "CustomGame Editor Win64 Development", 
            "intelliSenseMode": "msvc-x64", 
            "compileCommands": "", 
            "cStandard": "c17",
            "cppStandard": "c++17", 
            "includePath": [ 
                "${workspaceFolder}\\Intermediate\\**", 
                "${workspaceFolder}\\Plugins\\**", 
                "${workspaceFolder}\\Source\\**" 
            ],
            "defines": [ 
                "UNICODE", 
                "_UNICODE", 
                "__UNREAL__", 
                "UBT_COMPILED_PLATFORM=Windows", 
                "WITH_ENGINE=1", 
                "WITH_UNREAL_DEVELOPER_TOOLS=1", 
                "WITH_APPLICATION_CORE=1", 
                "WITH_COREUOBJECT=1" 
            ] 
        } 
    ],
    "version": 
}
```

- Abra o painel `Extensions`, procure pela extensão `C/C++` e clique em configurações.
<img width="637" height="659" alt="extensionsettings" src="https://github.com/user-attachments/assets/4bf0bf94-9c9c-4507-ae5f-62487da835f2" />

- Localize a entrada `C_Cpp: IntelliSense Engine Fallback` e habilite.
<img width="1185" height="301" alt="image" src="https://github.com/user-attachments/assets/e7a3280e-4acf-42bc-a327-a779f042707a" />

- Deverá aparecer um ícone de banco de dados na barra do VS Code.
<img width="780" height="77" alt="image" src="https://github.com/user-attachments/assets/df412e43-7393-4e2d-b0a8-3841e212c686" />

### Compilar e executar o projeto

- Abra o painel `Run and Debug`.
- Selecione a opção `Launch XPTO (Development)`.
<img width="594" height="324" alt="image" src="https://github.com/user-attachments/assets/441502ca-fa12-4c9d-b7a5-2d499e635ded" />

- Clique em `Play`, mas garanta que o `Unreal Editor` não esteja em execução no momento.

## Referência

[Unreal](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-code-for-unreal-engine)
