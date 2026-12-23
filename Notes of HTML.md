### HTML

#### Terminology of HTML

##### **element**:

 `<code>apples</code` is an element and `<code>` and `</code>` are element tags. "apples"

 is the element contents. 

1. The names of element tags are not case sensitive. Hence, we can write `<DIV>` or `<Div>` and browsers will recognise them. 
2. Not all empty elements make sense, such as `<code></code>`, but they are still valid in HTML. 
3. Whereas, some elements must be expressed in a single tag which is named *void elements*, such as `<hr/>, <br/>`. It is illegal to place any content in them. The forward flash is optional, while it is highly suggested to add it in these tags. 

##### **attribute**: 

Some keywords or preserved words used to configure elements are called attributes. 

1. Examples

   ```html
   <a class="link" href="./apple.html" id="fisrlingk">Apple</a>
   ```

   `class, href` are names of attributes. Note that some attributes are only used for some specified elements. Global attributes can be used every element. 

2. The value of attribute can be quoted with either "" or ''. 

3. Boolean attributes. They have no values.

   You don't need to assign value to boolean attributes, but it is valid to add blank `""` or `"disabled"` to some of them as follows. 

   ```html
   <!--2.1 Boolean attritutes-->
   <input disabled >
   <input disabled="" >
   <input disabled="disabled" >
   ```

### 1. Getting Started with HTML

#### 1.1) Using Elements

#### 1.2) Using Element Attributes

##### Using Custom Attributes

(1) We can define customised attributes with `data-` as prefix. 

```html
Enter your name: <input disabled="true" data-creator="adam" data-purpose="collection" />
```

#### 1.3) Creating an HTML Document

##### The Metadata

(1) The metadata is included in the `<head/>` element. Note that not only is the `<meta charset="UTF-8"/>` metadata, but `<title>` and others are also metadata. 

##### Understanding Parents, Children, Descendants and Siblings

```html
<!DOCTYPE HTMl>
<html>
    <head>
        <!--meta data goes here!-->
        <meta charset="UTF-8" >
        <title>Hi there!</title>
    </head>
    <body>
        I like <code>apples</code> and oranges.
    </body>
</html>
```

`<head>` and `<body>` are children to `<html>`. 

`<code>` is a descendant of `<html>`. Children are direct descendants. 

`<head>` and `<body>` are siblings.

#### 1.4) Using HTML Entities

To display reserved characters like `<, >`  in HTML, we should use HTML entities. 

```html
&lt; <!--It is "<"-->  &#60;
&gt; <!--It is ">"-->
```

Do note that the character of space( ) is omitted in the HTML, therefore, we have to use `&nbsp;` to represent a space character. 

#### 1.5) The HTML Global Attributes

##### The `accesskey` attribute

`accesskey` is used to set a hotkey of an element. As an illustration, the following HTML sets `n` is the `accesskey` of the element of `<input>`. Pressing `Alt + n` focuses on this element. 

Note that it is `Alt+Shift+n` in [Firefox](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/accesskey). 

Attention should be paid is that pressing the `accesskey` of a `submit` is equivalent to pressing the button instead of highlight it. 

```html
Name: <input type="text" name="name" accesskey="n" />
<input type="submit" value="Log In" accesskey="s" />
```

Why do we use `accesskey`? 

It is convenient for a user to use shortcuts to move between commonly used elements. 

Examples of websites using `accesskey`. 

[Wikipedia](https://en.wikipedia.org/wiki/Main_Page)

```html
<a href="/wiki/Main_Page" title="Visit the main page [Alt+Shift+z]" accesskey="z"><span>Main page</span></a>

<a data-mw-interface="" href="/wiki/Main_Page" title="View the content page [Alt+Shift+c]" accesskey="c" class=""><span>Main Page</span></a>
```

