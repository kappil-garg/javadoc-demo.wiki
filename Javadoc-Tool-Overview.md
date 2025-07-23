# Javadoc Tool Overview 📄

Learn how to write, generate, and host beautiful Java API documentation using the powerful `javadoc` tool.

---

## Javadoc Technology

Javadoc is a tool that parses the declarations and documentation comments in source files and generates HTML pages describing the classes, interfaces, constructors, methods, and fields.

You can use a Javadoc doclet to customize Javadoc output. A **doclet** is a program written with the Doclet API that specifies the content and format of the output. You can write a doclet to generate different types of output formats, such as **HTML,** **SGML,** **XML,** **RTF,** and **MIF.** Oracle provides a standard doclet for generating HTML-format API documentation.

In Java, you can create API documentation using the **Javadoc tool**. To document your code, you must use documentation comments (i.e., /**... */) to describe classes, methods, constructors, fields, etc.

Here’s a simplified version of the `JavadocDemo` class used in this project:

```java
/**
 * Calculates the cube of a number.
 *
 * @param number The number to cube.
 * @return Cube of the input.
 */
public static long calculateCube(long number) {
    return number * number * number;
}
```

🔗 [View the full source code](https://github.com/kappil-garg/javadoc-demo/blob/main/src/com/kapil/javadocdemo/JavadocDemo.java)

---

## How to Generate Javadoc

  1. Open your terminal.

  2. Navigate to your project root.

  3. Run the following command:

	javadoc -d "docs" src\com\kapil\javadocdemo\JavadocDemo.java

  4. Open the `docs/index.html` file in a browser to view the API documentation.

### Other Command Variants

  - To generate documentation in the same folder as the source file:

	javadoc SourceFileName.java

  - To generate documentation in a different folder:

	javadoc -d "Output Folder Path" SourceFileName.java

✅ This project uses:

```console
# Windows
javadoc -d "docs" src\com\kapil\javadocdemo\JavadocDemo.java

# macOS / Linux
javadoc -d docs src/com/kapil/javadocdemo/JavadocDemo.java
```

---

## Tip: Host It Online

Want to make it publicly accessible? Use GitHub Pages to **host **your generated `docs/` folder. 🌍

[See the Live Demo](https://kappil-garg.github.io/javadoc-demo/)

---
