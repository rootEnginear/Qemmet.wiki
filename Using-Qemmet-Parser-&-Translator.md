You can download the compiled build in the `build` folder. You will required to import the parser and (at least) one translator as modules inside your HTML file. You can include them in your project like this:

```html
<script type="module">
    import { parseQemmetString } from 'qemmet.js';
    import { translateQemmetString } from 'translators/qiskit.js';
</script>
```

First, you need to parse a Qemmet string by using the function `parseQemmetString(qemmet_string)`.

```js
const parsed_qemmet = parseQemmetString("2;;h1cx");
```

After parsing, you can translate the output into the target language by using the function from the translating module.

```js
const output = translateQemmetString(parsed_qemmet);
```

If you have multiple translating modules, you can rename them to differentiate the languages

```js
import { translateQemmetString as getQiskitString } from 'translators/qiskit.js';
import { translateQemmetString as getQASMString } from 'translators/qasm3.js';

const qiskit_code = getQiskitString(parsed_qemmet);
const qasm3_code = getQASMString(parsed_qemmet);
```