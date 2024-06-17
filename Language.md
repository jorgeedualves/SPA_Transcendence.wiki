Esta são as instruções para o Modulo de troca de idioma nas Páginas HTML:

1.  Configurar settings.py (Insira as seguintes configurações):**
> Configurar sua aplicação para utilizar o middleware de internacionalização

```python
MIDDLEWARE = [
'django.middleware.locale.LocaleMiddleware',
]
```
 > Configurar sua aplicação para utilizar o middleware de internacionalização
```python
USE_I18N = True
```
> Diretório para os arquivos de tradução
```python
LOCALE_PATHS = [
    os.path.join(BASE_DIR, 'locale'),
]
```
> Adicione mais idiomas conforme necessário
```python
LANGUAGES = [
    ('en', 'English'),
    ('es', 'Español'),
    ('pt-br', 'Portugues')
]
```
>Habilita tradução
```python
USE_I18N = True
```

***
2. **Criar Arquivos de Tradução**
>O Comando abaixo cria o diretório locale e gera o arquivo de mensagens para tradução
```shell
django-admin makemessages -l "sigla do ligua"

# Exemplo:
django-admin makemessages -l pt_BR
```

***
3. **Traduzir Mensagens**
>Após executar o comando makemessages, você encontrará um arquivo.po dentro de locale/”sigla da lingua”/LC_MESSAGES/django.po. Edite esse arquivo e forneça as traduções para as mensagens marcadas:
```shell

#: templates/exemplo.html:8
msgid "Hello, world!"
msgstr "Olá, mundo!"

#: templates/exemplo.html:9
msgid "This is a test."
msgstr "Isto é um teste."
```

***
4. **Marcar Mensagens para Tradução nos Templates**
>No seu arquivo HTML, marque as mensagens que precisam ser traduzidas utilizando o template tag **{% trans %}**
```html
<!-- templates/exemplo.html -->

{% load i18n %}
<!DOCTYPE html>
<html>
<head>
    <title>{% trans "Welcome" %}</title>
</head>
<body>
    <h1>{% trans "Hello, world!" %}</h1>
    <p>{{ "This is a test."|trans }}</p>
</body>
</html>
```

***
5. **Carregar Tags de Tradução**
> Certifique-se de carregar o módulo de tradução no topo dos seus templates
```html
{% load i18n %}
```

***
6. **Compile as Traduções**
>Após traduzir as mensagens no arquivo.po, compile as traduções (Toda vez que alterar os aquivos .po é preciso compila-los novamente)
```shell
django-admin compilemessages
```

***
7.Botão de Seleção de Idioma (Dropdown)
>Escolha onde quer criar um menu Dropdown (select) que permite ao usuário selecionar um idioma. Cada option
>Exemplo:
```html
<div class="languageSetter">
    <select class="language-dropdown">
        <option value="en" {% if language == 'en' %}selected{% endif %}><img src="{% static 'images/flags/en.svg' %}" alt="English" width="20"> English</option>
        <option value="br" {% if language == 'br' %}selected{% endif %}><img src="{% static 'images/flags/br.svg' %}" alt="Português" width="20"> Português</option>
        <option value="es" {% if language == 'es' %}selected{% endif %}><img src="{% static 'images/flags/es.svg' %}" alt="Español" width="20"> Español</option>
        <option value="fr" {% if language == 'fr' %}selected{% endif %}><img src="{% static 'images/flags/fr.svg' %}" alt="Français" width="20"> Français</option>
    </select>
</div>
```