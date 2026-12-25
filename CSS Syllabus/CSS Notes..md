# CSS Fundamentals, Selectors & Units

---

## 1. Introduction to CSS
* **CSS** stands for **Cascading Style Sheets** and is used for styling webpages.
* The current version of CSS is **CSS3**.
* By using CSS we can perform interactive animations on the webpage (@keyframs)
* By using CSS we can set the alignment for the webpage.
* CSS is all about properties and values.
	eg. properties: values.
		eg. height : 200px.
* CSS works using `property: value;` pairs.
* With CSS, we can:
  * Perform animations using `@keyframes`.
  * Make webpages **responsive** (arranging elements properly based on the height and width of the device).
  * Create and control the layout of a webpage.
* To create a CSS file, use the **`.css`** file extension.

### Three Ways to Write CSS Code
1. **Inline CSS**
   * Uses the `style` attribute directly inside the **opening tag** of an HTML element.
   * Has the **highest priority** compared to Internal and External CSS.
   * syntax - 
```css
	   <tag style = "property: value">......</tag>
```
1. **Internal CSS**
   * Written inside the `<style></style>` tag, which is placed inside the `<head>` section of an HTML document.
```css
   syntax- 
   <head>
	   <style>
		   targetElement{
			   property :value;
			   }
		</style>
	</head>
```
1. **External CSS**
   * Written in a separate `.css` file and linked to the HTML document using the `<link />` tag inside the `<head>` section:
   ```html
   <link rel="stylesheet" href="./filename.css" />
   ```

> **Note:** Between External and Internal CSS, priority depends on the **position** where the `<style>` or `<link>` tag is placed, because CSS executes **line by line, one after another** (whichever comes last overrides the earlier one).


---

## 2. CSS Selectors
**Selectors** are used for targeting HTML elements to apply styles. There are **5 main types** of selectors:
1. Simple Selector
2. Attribute Selector
3. Combinator Selector
4. Pseudo-Element Selector
5. Pseudo-Class Selector

---

### 1) Simple Selectors
Classified into **5 types**:

#### i) ID Selector (`#`)
* Targets a single HTML element uniquely using `#` followed by its `id` value.
* **Priority:** ID has the **highest priority** among simple selectors.
```css
#idname {
    property: value;
}
```

#### ii) Class Selector (`.`)
* Targets one or multiple HTML elements based on their `class` name using `.` (dot).
```css
.classname {
    property: value;
}
```

#### iii) Tag Name (Element) Selector
* Targets all HTML elements matching a specific tag name.
```css
tag {
    property: value;
}
```

#### iv) Group Selector (`,`)
* Targets multiple elements (tags, IDs, classes) at once by separating each selector with a **comma (`,`)**.
```css
tag, #id, .classname {
    property: value;
}
```

#### v) Universal Selector (`*`)
* Targets **all** HTML elements on the page using an asterisk (`*`).
* Usually placed at the very top of the CSS file (e.g., for CSS resets).
* **Priority:** Has the **least priority**.
```css
* {
    property: value;
}
```

---
### Example.
#### HTML File.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        h1{
            background-color: orange;
        }
        span{
            color: aqua;
        }
        h3{
            color: green;
        }
    </style>
    <link rel="stylesheet" href="Selector.css">
</head>
<body>
 
    <h1>headings1.1</h1>
    <h1>heading 1.2</h1>
    <h1 id="head1">heading 1.3</h1>
    <h1>heading 1.4</h1>
    <h1>heading 1.5</h1>
    <h1>heading 1.6</h1>
    <h2 class="demo">heading 2</h2>
    <pre>this is a pre tag </pre>
    <span class="demo">span tag</span>
    <p class="demo">this is a paragraph</p>
    <section class="demo2">Lorem ipsum dolor sit amet consectetur adipisicing elit. Animi quia asperiores ducimus facilis et quisquam expedita aliquam, ea necessitatibus, provident nobis quaerat suscipit cum commodi fuga. Itaque, cum eum. Rerum.</section>
    <div id="div1">div tag</div>
    <span class="demo2">span tag</span>
    <h3>heading</h3>

</body>
</html>

```
#### CSS FILE
```css
 h1{
    background-color: green;
    color: orange;
}

#head1{
    background-color: red;
    color: cornflowerblue;
}

.demo{
    background-color: yellow;
    color: blue;
}

.demo2,#div,h3{
    background-color: crimson;
}
 

 *{
    background-color: green;
 }
 h1{
    background-color: yellow;
 }

```

---

### 2) Attribute Selector
Targets HTML elements based on the presence or value of an attribute.
- It is used to target the html elements based in attribute name.
```css
/* Targeting by attribute name and specific value */
element[attributename="value"] {
    property: value;
}

/* Targeting by attribute name only */
element[attributename] {
    property: value;
}
```

---

### 3) Combinator Selectors *(Important)*
Targets HTML elements based on their **relationship** (parent-child or sibling relationship). There are **4 types**:

#### I) Descendant Selector (` `) *(Space)*
* Targets **both direct and indirect children** inside a parent element.
```css
parent_Element child_Element {
    property: value;
}
```

#### II) Child Selector (`>`)
* Targets **only the direct child** of an HTML element.
```css
parent_Element > child_Element {
    property: value;
}
```

#### III) Adjacent Sibling Selector (`+`)
* Targets only the **first nearest (immediately following) sibling** of an HTML element.
```css
sibling_Element + target_Element {
    property: value;
}
```

#### IV) General Sibling Selector (`~`)
* Targets **all following siblings** of an HTML element.
```css
sibling_Element ~ target_Element {
    property: value;
}
```

---

### 4) Pseudo-Element Selectors (`::`) *(Important)*
Targets a specific part of an HTML element (such as text or generated content) using double colons (`::`).
- It is used to target the text /content of html element and it has 6 types.
```css
target_element::pseudo_element_selector {
    property: value;
}
```

#### Six Types of Pseudo-Element Selectors
1. **`::first-letter`:** Targets the **first letter** of any block-level HTML element.(It is used to target the first letter of an html element)
2. **`::first-line`:** Targets the **first line** of any block-level HTML element.(It is used to target the first line of an html element)
3. **`::before`:** Inserts generated content at the **start** of an HTML element. Always requires the `content` property (`content: "";`). (it is used to add content in the starting of an html element and we should use content property)
4. **`::after`:** Inserts generated content at the **end** of an HTML element. Always requires the `content` property (`content: "";`). (it is used to add content in the ending of an html element and we should use content property)
5. **`::selection`:** Applies CSS styles when a user highlights/selects text on the webpage (default `background-color` is blue and text `color` is white).(it is used to apply css while selecting the html element and default background- color is blue and text color is white.)
6. **`::marker`:** Styles the bullet points or numbers of list items (`<li>`), though it does **not** support the `background` property.(it is used to give css for the list type.)

---
### html code

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="style1.css">
</head>
<body>
    <input type="text"><br>
    <input type="email"><br>
    <input type="email" required><br>
    <input type="password" name="pass"><br>
    <input type="password" name ="confirmpass"><br>
    <h4>This is a heading4</h4>
    <footer>copy</footer>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Autem quasi harum assumenda ex, facilis officia laudantium sit. Dolorum sunt cum soluta placeat cumque nostrum eos qui eum natus similique. Dolores. Lorem ipsum dolor sit amet consectetur, adipisicing elit. Laboriosam ipsa nemo qui voluptates vel saepe velit harum culpa, ea nulla? Doloremque perspiciatis quos laboriosam nemo, magnam at veritatis earum et.</p>
    <h5>heyyyy</h5>
    <ul>
        <li>list-item1</li>
        <li>list-item2</li>
        <li>list-item3</li>
    </ul>
</body>
</html>
```
### CSS code.
```css
input[name="pass"]{
    background-color: yellow;
}
input[name="confirmpass"]{
    background-color: grey;
}
input[required]{
    background-color: orange;
}
h4::first-letter{
    background-color: violet;
}
footer::first-letter{
    background-color: magenta;
    color: green;
}
p::first-line{
    background-color: yellow;
    color: red;
}
pre::first-line{
    background-color:green ;
}
pre::first-letter{
    background-color: red;
}
h5::before{
    content: "hello ";
}
h5::after{
    content: " welcome";
}
p::selection{
    background-color: pink;
    color: blue;
}
pre::selection{
    background-color: yellow;
    color: red;
}
li::marker{
    color: red;
    background-color: orange;
}
```

---

### 5) Pseudo-Class Selectors (`:`) *(Important)*
Targets elements based on their structural position or interactive state using a single colon (`:`).

```text
                    Pseudo-Class Selectors
                              │
             ┌────────────────┴────────────────┐
             ▼                                 ▼
  Structural Pseudo-Classes         Dynamic Pseudo-Classes
   • :first-child                    • :link    ┐
   • :last-child                     • :visited ├─ <a>
   • :nth-child()                    • :active  ┘
                                     • :focus   ── <input>, <textarea>
                                     • :hover   ── All HTML elements
```

```css
element:selector {
    property: value;
}
```

#### I) Structural Pseudo-Class Selectors
1. **`:first-child`:**
- Targets the **first child** element inside its parent.
- It is used to target the first children of the html element.
1. **`:last-child`:** 
- Targets the **last child** element inside its parent.
- It is used to target the last children of an html element.
1. **`:nth-child()`:** 
- Targets child elements based on a passed value—can be a **number** (e.g., `2`), `even`, or `odd`.
- It is used to target the html element based on the number which we are passing has an argument we can also pass "Even " or "Odd".

#### II) Dynamic Pseudo-Class Selectors
1. **`:link`:** 
- Targets an anchor tag (`<a>`) in its **unvisited** state.
- It is used to target the unvisited link and it is applicable for anchor tag.
2. **`:visited`:** 
- Targets an anchor tag (`<a>`) in its **visited** state.
- It is used to target the visited link and it is applicable for anchor tag.
3. **`:active`:** 
- Targets an HTML element at the moment the user **clicks** on it (active state of `<a>`).
- It is used to target the active link and it is applicable for an anchor tag.
4. **`:focus`:** 
- Targets an element when the user clicks inside it or navigates to it using the `Tab` key (commonly used on `<input>` and `<textarea>` tags).
- It is used to give CSS when the element is focused and it is applicable for `<input>` and `<textarea>` tag. 
5. **`:hover`:** 
- Applies CSS styles when the user places their cursor over **any HTML element**.
- When the user is placing the cursor it will apply the CSS it is used for all the HTML Elements.

---

## 3. CSS Units

CSS units are used for setting `height`, `width`, `border`, `font-size`, etc. They are divided into **two types**:
CSS units are used to set measurement for an html element that is we can set border thikness , font size , height & width etc
its has two types:-
1. **Absolute Units**
- They are the units  which are fixed that is it cannot be change & they are mm, cm, in, px, pc, pt.
1. **Relative Units**
-  This are the units which are not fixed i.e it  can be change based on parent element, root element, screensize.

### 1) Absolute Units
* **Fixed units** that do **not** depend on parent elements, root elements, or screen size—their values never change.
* **Units:** `mm`, `cm`, `in`, `px` (pixels), `pc` (picas), `pt` (points).

| Unit | Equivalent Value | Notes |
| :--- | :--- | :--- |
| `10mm` | `1cm` | Millimeters / Centimeters |
| `1in` | `2.54cm` | Inches |
| `1px` | `1/96` of `1in` | Most commonly used on screens |
| `1pc` | `1/6` of `1in` | Greatest among `pc`, `pt`, `px` |
| `1pt` | `1/72` of `1in` | Points |

### 2) Relative Units
* **Flexible units** that are not fixed—their computed value changes depending on the parent element, root element, or screen dimensions.
* **Units:** `em`, `rem`, `%`, `vw`, `vh`.

1. **`em`:**
   * Relative to the **parent element's** font size. If the parent element's value changes, the child element's value scales accordingly (`1em = 1 * parent element value`).
   * it is relative to the parent element 1em = 1 * parent element value 
2. **`rem` (Root `em`):**
   * Relative to the **root element (`<html>`)**. Changes only if the root element's font size changes (`1rem = 1 * root element value`).
   * it is relative to the root element & if we are not passing any values then it will take default value as 16 (html)
3. **`%` (Percentage):**
   * Sets `height` and `width` for a child element relative to its **parent element's** height and width (`100%` = full height/width of the parent).
   * it is used to set height & width for the child element based on parent element 
4. **`vw` (Viewport Width):**
   * Sets width relative to the browser screen width (`1vw = 1%` of whole screen width; `100vw` = full screen width).
   * it is used to set the screen width 
1. **`vh` (Viewport Height):**
   * Sets height relative to the browser screen height (`1vh = 1%` of whole screen height; `100vh` = full screen height).
   * it is used to set the screen height 
   * hole screen size = 100vh , 100vw

 > [!note] Note 
> %, vw, vh are used to setting height & width where as em & rem for the font size........


> **Note:**
> * **`%`, `vw`, and `vh`** are primarily used for setting **`height` and `width`**.
> * **`em` and `rem`** are primarily used for setting **`font-size`** for HTML elements.

# CSS Box Model, Typography, Backgrounds, Display & Flexbox

---

## 1. CSS Box Model
* Every HTML element is wrapped inside a rectangular box so that it can be properly structured and aligned on the webpage.
* It is used for wrapping the HTML Element so that it will be properly organized and structured inside a box.
* It has 3 properties:- 1. padding, 2. border, 3. margin.
* The Box Model allows us to control spacing and borders around an element and consists of **three core properties**:
  1. **`border`**
  2. **`padding`**
  3. **`margin`**

```text
┌────────────────────────────────────────────────────────┐
│                       Margin (Top)                     │
│  ┌──────────────────────────────────────────────────┐  │
│  │                     Border                       │  │
│  │  ┌────────────────────────────────────────────┐  │  │
│  │  │               Padding (Top)                │  │  │
│  │  │  ┌──────────────────────────────────────┐  │  │  │
│  │  │  │                                      │  │  │  │
│  │  │  │               Content                │  │  │  │
│  │  │  │                                      │  │  │  │
│  │  │  └──────────────────────────────────────┘  │  │  │
│  │  │              Padding (Bottom)              │  │  │
│  │  └────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────┘  │
│                     Margin (Bottom)                    │
└────────────────────────────────────────────────────────┘
```

# CSS Box Model

<div style="background-color: #ffe0b2; border: 2px dashed #f57c00; padding: 12px 16px; border-radius: 6px; font-family: sans-serif; color: #1e1e1e; text-align: center; max-width: 520px; margin: 16px auto; font-size: 13px; font-weight: 600;">
  <div>top margin</div>
  <div style="display: flex; align-items: center; justify-content: space-between; margin: 8px 0;">
    <span style="writing-mode: vertical-rl; transform: rotate(180deg); padding-right: 6px;">left margin</span>
    
    <!-- BORDER LAYER -->
    <div style="flex: 1; background-color: #a5d6a7; border: 2px solid #2e7d32; padding: 12px 16px; border-radius: 4px;">
      <div>top border</div>
      <div style="display: flex; align-items: center; justify-content: space-between; margin: 8px 0;">
        <span style="writing-mode: vertical-rl; transform: rotate(180deg); padding-right: 6px;">left border</span>
        
        <!-- PADDING LAYER -->
        <div style="flex: 1; background-color: #80deea; border: 2px dashed #00838f; padding: 12px 16px; border-radius: 4px;">
          <div>top padding</div>
          <div style="display: flex; align-items: center; justify-content: space-between; margin: 8px 0;">
            <span style="writing-mode: vertical-rl; transform: rotate(180deg); padding-right: 6px;">left padding</span>
            
            <!-- CONTENT LAYER -->
            <div style="flex: 1; background-color: #e3f2fd; border: 2px solid #1565c0; padding: 24px 16px; border-radius: 4px; font-size: 15px; font-weight: bold;">
              Content
            </div>
            
            <span style="writing-mode: vertical-rl; padding-left: 6px;">right padding</span>
          </div>
          <div>bottom padding</div>
        </div>
        
        <span style="writing-mode: vertical-rl; padding-left: 6px;">right border</span>
      </div>
      <div>bottom border</div>
    </div>
    
    <span style="writing-mode: vertical-rl; padding-left: 6px;">right margin</span>
  </div>
  <div>bottom margin</div>
</div>

### Layer Breakdown (Inside Out)
* **Content** *(Blue)*: The actual text, image, or media inside the element.
* **Padding** *(Cyan)*: Transparent space clearing an area around the content (inside the border).
* **Border** *(Green)*: A line wrapping around the padding and content.
* **Margin** *(Orange)*: Transparent space clearing an area outside the border, separating the element from neighbors.


### 1) `border`
* Used for setting the border around an HTML element.
* Takes **three values**: `thickness`, `style` (`solid`, `dotted`, `dashed`, etc.), and `color`.
* It is used to set the border for the html element and it takes 3 values: 1. thickness, 2. style (solid, dotted, dashed), 3. color.
* Alternatively we can use border left, border right, bottom top, border bottom.
* **Syntax:**
  ```css
  border: thickness style color;
  /* Example: border: 2px solid black; */
  ```
* **Individual side properties:** `border-left`, `border-right`, `border-top`, `border-bottom`.

### 2) `padding`
* Provides space **between the content and the border** (inside the element).
* It is used to give the space between content and border.
* we can pass 1 value, 2 value and 4 values.
* **Shorthand values:**
  * **1 value:** `padding: value;` $\rightarrow$ applies to **all 4 sides** (`top`, `right`, `bottom`, `left`).
  * **2 values:** `padding: value1 value2;` $\rightarrow$ `value1` (`top`, `bottom`), `value2` (`left`, `right`).
  * **4 values:** `padding: value1 value2 value3 value4;` $\rightarrow$ `top`, `right`, `bottom`, `left` (clockwise).
* **Individual side properties:** `padding-left`, `padding-right`, `padding-top`, `padding-bottom`.
## CSS Padding Shorthand Syntax

<div style="font-family: sans-serif; max-width: 560px; margin: 16px auto; display: flex; flex-direction: column; gap: 14px; color: #1e1e1e;">

  <!-- ONE VALUE -->
  <div style="background-color: #e0f7fa; border-left: 5px solid #00838f; padding: 12px 16px; border-radius: 6px;">
    <div style="font-weight: 700; font-size: 14px; color: #006064; margin-bottom: 6px;">1. One Value (All Directions)</div>
    <div style="font-family: monospace; font-size: 14px; background: rgba(255,255,255,0.65); padding: 6px 10px; border-radius: 4px;">
      padding: <span style="background-color: #80deea; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value1</span>;
    </div>
    <div style="font-size: 13px; margin-top: 6px;">
      ↳ Applies to <b>top, right, bottom, and left</b> equally.
    </div>
  </div>

  <!-- TWO VALUES -->
  <div style="background-color: #e1f5fe; border-left: 5px solid #0288d1; padding: 12px 16px; border-radius: 6px;">
    <div style="font-weight: 700; font-size: 14px; color: #01579b; margin-bottom: 6px;">2. Two Values (Vertical | Horizontal)</div>
    <div style="font-family: monospace; font-size: 14px; background: rgba(255,255,255,0.65); padding: 6px 10px; border-radius: 4px;">
      padding: <span style="background-color: #81d4fa; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value1</span> <span style="background-color: #a5d6a7; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value2</span>;
    </div>
    <div style="display: flex; gap: 20px; font-size: 13px; margin-top: 8px;">
      <div><span style="background-color: #81d4fa; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value1</span> → <b>top & bottom</b></div>
      <div><span style="background-color: #a5d6a7; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value2</span> → <b>left & right</b></div>
    </div>
  </div>

  <!-- FOUR VALUES -->
  <div style="background-color: #f3e5f5; border-left: 5px solid #8e24aa; padding: 12px 16px; border-radius: 6px;">
    <div style="font-weight: 700; font-size: 14px; color: #4a148c; margin-bottom: 6px;">3. Four Values (Clockwise: Top → Right → Bottom → Left)</div>
    <div style="font-family: monospace; font-size: 14px; background: rgba(255,255,255,0.65); padding: 6px 10px; border-radius: 4px;">
      padding: 
      <span style="background-color: #ffab91; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value1</span> 
      <span style="background-color: #fff59d; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value2</span> 
      <span style="background-color: #80cbc4; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value3</span> 
      <span style="background-color: #ce93d8; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value4</span>;
    </div>
    <div style="display: flex; flex-wrap: wrap; gap: 12px; font-size: 13px; margin-top: 8px;">
      <div><span style="background-color: #ffab91; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value1</span> → <b>top</b></div>
      <div><span style="background-color: #fff59d; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value2</span> → <b>right</b></div>
      <div><span style="background-color: #80cbc4; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value3</span> → <b>bottom</b></div>
      <div><span style="background-color: #ce93d8; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value4</span> → <b>left</b></div>
    </div>
  </div>

</div>

### Quick Code Examples
```css
/* 1 value: all 4 sides = 20px */
padding: 20px;

/* 2 values: top & bottom = 10px, left & right = 30px */
padding: 10px 30px;

/* 4 values: top = 10px, right = 20px, bottom = 30px, left = 40px */
padding: 10px 20px 30px 40px;
```



### 3) `margin`
* Provides space **outside of the border** (between adjacent elements).
* It is used to give the space outside of the border.
* we can pass  1 value, 2 value and 4 values.
* **Shorthand values:**
  * **1 value:** `margin: value;` $\rightarrow$ applies to **all 4 sides** (`top`, `right`, `bottom`, `left`).
  * **2 values:** `margin: value1 value2;` $\rightarrow$ `value1` (`top`, `bottom`), `value2` (`left`, `right`).
  * **4 values:** `margin: value1 value2 value3 value4;` $\rightarrow$ `top`, `right`, `bottom`, `left` (clockwise).
* **Individual side properties:** `margin-left`, `margin-right`, `margin-top`, `margin-bottom`.
* alternatively we can use margin top, margin bottom, margin left, margin right.
* if we are not passing the values for the left direction then whatever the value for the right will be there it will take the same value.
## CSS Margin Shorthand Syntax

<div style="font-family: sans-serif; max-width: 560px; margin: 16px auto; display: flex; flex-direction: column; gap: 14px; color: #1e1e1e;">

  <!-- ONE VALUE -->
  <div style="background-color: #ffe0b2; border-left: 5px solid #f57c00; padding: 12px 16px; border-radius: 6px;">
    <div style="font-weight: 700; font-size: 14px; color: #e65100; margin-bottom: 6px;">1. One Value (All Directions)</div>
    <div style="font-family: monospace; font-size: 14px; background: rgba(255,255,255,0.65); padding: 6px 10px; border-radius: 4px;">
      margin: <span style="background-color: #ffcc80; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value1</span>;
    </div>
    <div style="font-size: 13px; margin-top: 6px;">
      ↳ Applies to <b>top, right, bottom, and left</b> equally.
    </div>
  </div>

  <!-- TWO VALUES -->
  <div style="background-color: #e1f5fe; border-left: 5px solid #0288d1; padding: 12px 16px; border-radius: 6px;">
    <div style="font-weight: 700; font-size: 14px; color: #01579b; margin-bottom: 6px;">2. Two Values (Vertical | Horizontal)</div>
    <div style="font-family: monospace; font-size: 14px; background: rgba(255,255,255,0.65); padding: 6px 10px; border-radius: 4px;">
      margin: <span style="background-color: #81d4fa; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value1</span> <span style="background-color: #a5d6a7; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value2</span>;
    </div>
    <div style="display: flex; gap: 20px; font-size: 13px; margin-top: 8px;">
      <div><span style="background-color: #81d4fa; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value1</span> → <b>top & bottom</b></div>
      <div><span style="background-color: #a5d6a7; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value2</span> → <b>left & right</b></div>
    </div>
  </div>

  <!-- FOUR VALUES -->
  <div style="background-color: #f3e5f5; border-left: 5px solid #8e24aa; padding: 12px 16px; border-radius: 6px;">
    <div style="font-weight: 700; font-size: 14px; color: #4a148c; margin-bottom: 6px;">3. Four Values (Clockwise: Top → Right → Bottom → Left)</div>
    <div style="font-family: monospace; font-size: 14px; background: rgba(255,255,255,0.65); padding: 6px 10px; border-radius: 4px;">
      margin: 
      <span style="background-color: #ffab91; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value1</span> 
      <span style="background-color: #fff59d; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value2</span> 
      <span style="background-color: #80cbc4; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value3</span> 
      <span style="background-color: #ce93d8; padding: 2px 6px; border-radius: 3px; font-weight: bold;">value4</span>;
    </div>
    <div style="display: flex; flex-wrap: wrap; gap: 12px; font-size: 13px; margin-top: 8px;">
      <div><span style="background-color: #ffab91; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value1</span> → <b>top</b></div>
      <div><span style="background-color: #fff59d; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value2</span> → <b>right</b></div>
      <div><span style="background-color: #80cbc4; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value3</span> → <b>bottom</b></div>
      <div><span style="background-color: #ce93d8; padding: 1px 5px; border-radius: 3px; font-weight: bold;">value4</span> → <b>left</b></div>
    </div>
  </div>

</div>

### Quick Code Examples
```css
/* 1 value: all 4 sides = 20px */
margin: 20px;

/* 2 values: top & bottom = 10px, left & right = 30px */
margin: 10px 30px;

/* 4 values: top = 10px, right = 20px, bottom = 30px, left = 40px */
margin: 10px 20px 30px 40px;
```


> **Note:** `margin` can accept **both `+ve` and `-ve` values**, whereas `padding` only accepts **`+ve` values**.

---

## 2. Font & Text Properties

1. **`color`:** Sets the text color.
2. **`text-align`:** Sets horizontal text alignment (`left (default)`, `right`, `center`, `justify`).
3. **`text-decoration`:** Adds or removes decorative lines on text (`underline`, `overline`, `line-through`, `none (default)`).
4. **`text-transform`:** Controls text capitalization:
   * `uppercase`: Converts every letter into UPPERCASE.
   * `lowercase`: Converts every letter into lowercase.
   * `capitalize`: Converts the first letter of each word into Uppercase.
5. **`font-size`:** Sets the size of the text.
6. **`font-weight`:** Sets the thickness/boldness of the text (numeric values from `100` to `900`, or keywords like `bold`, `bolder`, `lighter`).(It is used to set the thickness for the font and we can pass the values between 100 to 900 and we can use bold, bolder, lighter).
7. **`letter-spacing`:** Sets the space between individual letters.
8. **`word-spacing`:** Sets the space between words.
9. **`font-family`:** Sets the typeface for the text; accepts multiple fallback font names (e.g., `Arial, "Times New Roman", "Courier New"`).(It is used to set the style of the font and we can pass multiple values)
10. **`list-style`:** Changes the marker type of an unordered list (`disc`, `circle`, `square`, `none`).(It is used to set the type of the unordered list  and we can pass circle, sqaure, non, etc)
11. **`text-indent`:** Adds indentation space before the first line of a paragraph.
12. **`border-radius`:** Rounds the corners/edges of an element's border. It is a shorthand property for:
    (It is used to set the curve at every edges of an HTML Element.)
    * `border-top-left-radius`
    * `border-top-right-radius`
    * `border-bottom-right-radius`
    * `border-bottom-left-radius`
13. **`text-shadow`:** Adds a shadow to text and accepts four values (`x-offset`, `y-offset`, `blur/opacity`, `color`):
	(It is used for providing the shadow for the text and it takes 4 values:)
    * **`x-direction`:** `+ve` shifts shadow to the **right**; `-ve` shifts shadow to the **left**.(if the value is positive shadow goes right and if negative then left)
    * **`y-direction`:** `+ve` shifts shadow **downward**; `-ve` shifts shadow **upward (top)**.(if the value is positive shadow goes down and if negative then up)
    * **Blur / Opacity:** Controls the softness/transparency of the shadow.(It is used to set the transparency for the shadow)
    * **Color:** Sets the shadow color.(It is used to set the color for the shadow)
14. **`box-shadow`:** Adds a shadow around an element's box and also accepts `x-direction`, `y-direction`, `blur/spread`, and `color`.(it is used for providing an shadow for the box and its takes 4 values 
     a. X direction, b. Y direction , c. Opacity d. color (we can pass 5 value also to set the blur radiaus(or direction)))

> **Important Question: How to convert a square into a circle using `border-radius`?**
> Make the element's `width` and `height` equal, and set `border-radius: 50%;`:
> ```css
> div {
>     width: 200px;
>     height: 200px;
>     border-radius: 50%;
>     background-color: red;
> }
> ```

---

## 3. Background Properties

1. **`background-color`:** Sets a solid background color for an HTML element (accepts a single color value).
2. **`background`:** Sets one or multiple gradient backgrounds using the `linear-gradient()` function:
   * Takes a direction (`to left`, `to top`, `to bottom` *(default)*, `to right`) followed by two or more colors.
   ```css
   background: linear-gradient(to right, red, blue);
   ```
3. **`background-image`:** Sets a background image using the `url("")` function, which takes the image path as its argument:
   ```css
   background-image: url("./image.jpg");
   ```
4. **`background-size`:** Controls the dimensions of the background image:
   * Manual dimensions: Pass `width` and `height` values (e.g., `background-size: 300px 200px;`).
   * **`contain`:** Scales the image to fit completely inside the container; repeats the image if extra space remains (unless `no-repeat` is set).
   * **`cover`:** Scales and crops the image while preserving its aspect ratio to completely fill the container without repeating.
5. **`background-repeat`:** Controls whether a background image tiles (`repeat` *(default)* or `no-repeat`).
6. **`background-position`:** Sets the starting position of the background image (`left`, `right`, `center`, `top`, `bottom`, `start` *(default)*).

---

## 4. Universal Reset & `box-sizing` *(Important)*

> **Important Question: Why do we target the Universal Selector (`*`) with `margin: 0; padding: 0; box-sizing: border-box;`?**
(
- browser has a default behavior of providing the default margin & padding so for removing the default margin & padding we should  provide margin:0 and padding : 0.
- Box sizing is a property which takes 2 values 1. content-box(default value), 2. border-box.
- If the value is content box then border thickness and padding will get added to the height and width.
- If the value is border-box then border thickness and padding will not get added to the height and width
)
> * Every browser applies default `margin` and `padding` to HTML elements. Setting `margin: 0;` and `padding: 0;` inside `* { ... }` removes those browser defaults so layouts start cleanly.
> * **`box-sizing`** accepts two values:
>   1. **`content-box` *(Default)*:** Adds `padding` and `border` thickness *on top of* the element's specified `width` and `height`, increasing its total rendered size.
>   2. **`border-box`:** Includes `padding` and `border` *inside* the specified `width` and `height`, keeping the element's total size fixed.

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <!-- <link rel="stylesheet" href="./style.css"> -->
    <link rel="stylesheet" href="./style.css">
</head>
<body>
    <h1>heading1</h1>
    <p>Lorem ipsum dolor sit amet consectetur.</p>  
    <span>span tag</span>  
</body>
</html>
```

```css
*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

h1{
    height: 200px;
    width: 150;
    box-sizing: border-box;
    border: 1px solid black;
    padding: 5px;
}
span{
    border: 2px solid black
    ;
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        *{
            margin: 0;
            padding: 0px;
            box-sizing: border-box;
        }
        div{
            height: 200px;
            width: 200px;
            border: 1px solid black ;
            padding: 10px;
        }

        #box1{
            background-color: rgb(255 0 0);
            /* box-sizing: border-box; */
        }

        #box2{
             background-color: rgb(229, 245, 11);
            /* box-sizing: border-box; */
        } 
    </style>
</head>
<body>

     <div id="box1">Box1</div>
      <div id="box2">Box2</div>
    
</body>
</html>
```
---

## 5. `display` Property
The `display` property defines how an element is rendered in the webpage layout and accepts **6 primary values**:
1. `block`
2. `inline-block`
3. `inline`
4. `none` *(Important)*
5. `flex` *(Important)*
6. `grid` *(Important)*

### `display: none` vs. `visibility: hidden` *(Important)*

| Property | Behavior in Layout | Space Reservation |
| :--- | :--- | :--- |
| **`display: none`** | Completely removes the element from the layout | Does **not** reserve any space |
| **`visibility: hidden`** | Makes the element invisible on the page | **Reserves** the empty space in the layout |

> **Note:** When designing modern applications and hiding/removing elements from the layout dynamically, `display: none` is standard.

---
### Display property notes by mam 
- It defines how the HTML element will be displayed in the webpage and it takes 6 values:
	1. inline.
	2. inline-block
	3. block.
	4. flex.
	5. grid.
	6. none.
#### Difference between visibility : hidden and display : none (important )
- Both the properties are used for disapearing the HTML element from the webpage
- But the difference between visibility : hidden and display : none is that visibility : hidden will reserve the space but display : none will not reserve the space.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        h1{
            display: inline;
            height: 100px;
            width: 200px;
        }
        span{
            display: block;
            height: 200px;
            width: 300px;
        }
        p{
            display: inline-block;
            height: 150px;
        }
        h4{
            display: none;
            visibility: hidden;
        }
    </style>
</head>
<body>
    <h1>heading1</h1>
    <span>span tag</span>
    <p>Lorem ipsum dolor sit amet consectetur.</p>
    <h2>heading2</h2>
    <h3>heading3</h3>
    <h4>heading4</h4>
    <h5>heading5</h5>
</body>
</html>
```
---

## 6. Flexbox (`display: flex`) *(Important)*
* `display: flex` arranges child elements in a **row** or **column** direction inside a parent container.
* `display: flex` must always be applied to the **parent container**. By default, it arranges items in a **`row`** direction.

### I) `flex-direction`
Defines the main axis direction along which flex items are arranged:
1. `row` *(default)*
2. `column`
3. `row-reverse`
4. `column-reverse`

### II) `align-items` (Cross-Axis Alignment)
Aligns flex items along the **cross axis** inside the parent container (applied to the parent):
* **Values:** `start` *(default)*, `center`, `end`.
* When `flex-direction: row`, `align-items` aligns items **vertically**.
* When `flex-direction: column`, `align-items` aligns items **horizontally**.

```text
flex-direction: row                 flex-direction: column
(align-items = Vertical)            (align-items = Horizontal)

┌──────────────┐                    ┌────┬────┬────┐
│ [ ][ ][ ]    │ ◀─ start           │[  ]│    │    │
│              │                    │[  ]│[  ]│    │
│ [ ][ ][ ]    │ ◀─ center          │    │[  ]│[  ]│
│              │                    │    │    │[  ]│
│ [ ][ ][ ]    │ ◀─ end             └────┴────┴────┘
└──────────────┘                    start center end
```

### III) `justify-content` (Main-Axis Alignment)
Aligns flex items along the **main axis** inside the parent container:
* When `flex-direction: row`, aligns items **horizontally**.
* When `flex-direction: column`, aligns items **vertically**.
* **Values:**
  1. **`flex-start`:** Packs items toward the start of the container.
  2. **`flex-end`:** Packs items toward the end of the container.
  3. **`center`:** Centers items along the main axis.
  4. **`space-between`:** Distributes equal space *between* items (first and last items touch the edges).
  5. **`space-around`:** Distributes equal space *around* each item (half-size space on outer edges).
  6. **`space-evenly`:** Distributes completely equal space everywhere, including between items and container edges.

### IV) `gap`
* Sets custom spacing between flex items without needing margins:
  * Gives a **column/horizontal gap** between items when `flex-direction: row`.
  * Gives a **row/vertical gap** between items when `flex-direction: column`.
---
# Display: Flex - MAM NOTES
- It is used for arranging the HTML Element in one direction i.e row or column.
- By default it will arrange the HTML Element in row direction.
- Every flex properties must be passed to the parent element including display : flex.

## Flex-Direction.
- It defines the direction of the Flex and it takes multiple values like :
	1. row (default).
	2. row-reverse.
	3. column.
	4. column-reverse.
---
## Gap
- its is a property which is used for providing customized gap between the HTML Elements.
---
## Align Item
- It is used for arranging the HTML Element in opposite direction i.e if the flex- direction is a row then it will arrange in a vertical direction.
- If the flex - direction is a column then align items will arrange the HTML Element in horizontal direction.
- It takes 3 values:-
	 1. start (default value)
	 2. center
	 3. end

```
flex-direction: row                 flex-direction: column
(align-items = Vertical)            (align-items = Horizontal)

┌──────────────┐                    ┌────┬────┬────┐
│ [ ][ ][ ]    │ ◀─ start           │[  ]│    │    │
│              │                    │[  ]│[  ]│    │
│ [ ][ ][ ]    │ ◀─ center          │    │[  ]│[  ]│
│              │                    │    │    │[  ]│
│ [ ][ ][ ]    │ ◀─ end             └────┴────┴────┘
└──────────────┘                    start center end
```

## Justify content 
- It is used for arranging the HTML Element within parent Container but in same direction.
- If the flex direction is a row then justify content will arrange the HTML Element in horizontal direction
- If the flex- direction is a column then justify content will arrange the HTML Element in vertical direction.
- It takes 6 values:- 
	1. start (default values)
	2. center
	3. end
	4. space-between
	5. space-around
	6. space-evenly

---

# CSS Grid, Positions, Transforms & Animations

---

## 1. CSS Grid (`display: grid`)
* `display: grid` arranges HTML elements in **both directions** (row as well as column direction) inside a parent container.
* Every grid property—including `display: grid`—must be applied to the **parent container element**.

### Grid Properties

#### 1) `grid-template-rows`
* Defines the **number of rows** and the **height/length of each row**.
* Pass length values (e.g., absolute units like `px`), where the number of values equals the number of rows created.
* Alternatively, use the **`repeat()`** function, which takes two arguments:
  ```css
  grid-template-rows: repeat(no_of_rows, length_of_rows);
  /* Example: grid-template-rows: repeat(3, 100px); */
  ```

#### 2) `grid-template-columns`
* Defines the **number of columns** and the **width/length of each column**.
* Pass length values (e.g., `px`) or use the **`repeat()`** function:
  ```css
  grid-template-columns: repeat(no_of_columns, length_of_columns);
  /* Example: grid-template-columns: repeat(4, 150px); */
  ```

#### 3) `gap`
* Provides spacing between grid rows and columns (`row-gap` and `column-gap`):
  * If **two values** are passed (`gap: 20px 10px;`), the **first value** sets `row-gap` and the **second value** sets `column-gap`.
  * Alternatively, use individual properties: **`row-gap`** and **`column-gap`**.

---

## 2. CSS Positions (`position`)
* The `position` property defines how an HTML element is positioned on the webpage.
* Takes **5 values**: `static` *(default)*, `fixed`, `sticky`, `relative`, and `absolute`.
* Positioned elements (except `static`) use **offset helper properties**: `top`, `bottom`, `left`, and `right`.

### Comparison of CSS Position Values

| Value | Normal Flow | Accepts `top`/`left`/`right`/`bottom` | Scrolls with Page? | Key Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **`static`** *(Default)* | Yes | No | Yes | Elements follow the normal document flow. |
| **`fixed`** | No | Yes | **No** | Stays fixed in the same viewport position even while scrolling. |
| **`sticky`** | Yes (until threshold) | Yes | Until threshold | Combination of `relative` and `fixed`; sticks once it reaches the scrolling edge. |
| **`relative`** | Yes (space reserved) | Yes | Yes | Offsets the element slightly from its original position while **reserving its original space**. |
| **`absolute`** | No (removed from flow) | Yes | Yes | Positioned relative to its **nearest positioned ancestor/parent** element. |

### Detailed Notes on Each Position Value

1. **`static` *(Default)*:**
   * Arranges elements in the normal flow of the webpage.
   * Does **not** accept `top`, `left`, `right`, or `bottom`.
   * Scrolls normally when the user scrolls the webpage.
2. **`fixed`:**
   * Accepts `top`, `left`, `right`, and `bottom`.
   * Remains locked in the exact same position on the screen even when scrolling the webpage.
3. **`sticky`:**
   * Acts as a combination of `relative` and `fixed`—scrolls normally until it hits the specified scrolling edge (`top`, `bottom`, etc.), then acts like `fixed`.
4. **`relative`:**
   * Remains in the normal document flow and **reserves its original space**, while allowing slight shifts from its original position using `top`, `left`, `right`, and `bottom`.
   * Scrolls along with the webpage.
5. **`absolute`:**
   * Removed from the normal document flow and positioned relative to its nearest positioned ancestor/parent element.
   * Accepts `top`, `bottom`, `left`, and `right`, and scrolls with the webpage.
   * **Parent–Child Pattern:** To position a child element freely inside a specific parent container, give the **parent** `position: relative;` and the **child** `position: absolute;`.

---

## 3. CSS Transforms (`transform`)
* The `transform` property modifies an HTML element's appearance or position (moving, resizing, rotating, or slanting).
* Takes **four primary functions**: `translate`, `scale`, `rotate`, and `skew`.

### 1) `translate` (Moving Elements)
* Moves an HTML element horizontally (`X`), vertically (`Y`), or in both directions:
  * **`translateX(value)`:** Moves along the **X-axis** (`+ve` moves **right**; `-ve` moves **left**).
  * **`translateY(value)`:** Moves along the **Y-axis** (`+ve` moves **down**; `-ve` moves **up**).
  * **`translate(x, y)`:** Moves the element along **both X and Y directions** simultaneously.

### 2) `scale` (Resizing Elements)
* Changes the size (`width` and `height`) of an HTML element:
  * Value `= 1`: No change in size.
  * Value `> 1`: Increases the size.
  * Value `< 1`: Decreases the size.
* **Functions:**
  * **`scaleX(value)`:** Changes the **width**.
  * **`scaleY(value)`:** Changes the **height**.
  * **`scale(x, y)`:** Changes **both width and height**.

### 3) `rotate` (Rotating Elements)
* Rotates an HTML element clockwise or counter-clockwise using **degree (`deg`)** values:
  * **Positive degree** (e.g., `rotate(45deg)`): Rotates **clockwise**.
  * **Negative degree** (e.g., `rotate(-45deg)`): Rotates **anti-clockwise**.

### 4) `skew` (Slanting / Stretching Elements)
* Slants or stretches an HTML element along the X/Y axes using **degree (`deg`)** values (e.g., `skew(20deg)`).

---

## 4. CSS Animations (`@keyframes`)
* **Animations** gradually change one or more CSS properties from one state to another over a period of time (such as changing size, moving an element, etc.).
* To create an animation, define rules using the **`@keyframes`** rule along with a custom **identifier (animation name)**.

### `@keyframes` Syntax

#### Method 1: Using `from` and `to`
```css
@keyframes animation_name {
    from {
        /* Start state */
        property: value;
    }
    to {
        /* End state */
        property: value;
    }
}
```

#### Method 2: Using Percentage (`%`) Steps
Percentage units divide the total animation duration into multiple stages:
```css
@keyframes animation_name {
    0% {
        property: value;
    }
    25% {
        property: value;
    }
    100% {
        property: value;
    }
}
```

### Animation Properties
1. **`animation-name`:** Specifies the identifier name of the `@keyframes` animation to apply.
2. **`animation-duration`:** Specifies how long one cycle of the animation takes to complete (in seconds, e.g., `2s`).
3. **`animation-delay`:** Defines the waiting time before the animation starts (in seconds, e.g., `1s`).
4. **`animation-iteration-count`:** Defines how many times the animation should run:
   * Default value is `1`.
   * Use **`infinite`** to run the animation continuously.
5. **`animation-timing-function`:** Defines the speed curve of the animation:
   * **`ease`:** Starts slow $\rightarrow$ fast $\rightarrow$ ends slow.
   * **`ease-in`:** Starts slowly.
   * **`ease-out`:** Ends slowly.
   * **`ease-in-out`:** Starts and ends slowly.
   * **`linear`:** Constant (same) speed from start to finish.

> **Note (`opacity`):** The `opacity` property defines the transparency level of an HTML element:
> * `1` $\rightarrow$ Fully **visible**
> * `0.5` $\rightarrow$ Semi-transparent (**middle**)
> * `0` $\rightarrow$ Completely **transparent** (invisible)

