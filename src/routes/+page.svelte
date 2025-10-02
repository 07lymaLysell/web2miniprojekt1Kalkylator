<script>
   import KeyBoard from "$lib/components/KeyBoard.svelte";

   let display = "";
   function calculate() {
      try {
         const tokens = display.split(" ");
         for (let op of ["*", "/", "+", "-"]) {
            while (tokens.includes(op)) {
               const index = tokens.indexOf(op);
               const left = parseFloat(tokens[index - 1]);
               const right = parseFloat(tokens[index + 1]);

               if (isNaN(left) || isNaN(right)) {
                  display = "error";
                  return;
               }

               let result;
               switch (op) {
                  case "*":
                     result = left * right;
                     break;
                  case "/":
                     if (right == 0) {
                        display = "division med noll";
                        return;
                     }
                     result = left / right;
                     break;
                  case "+":
                     result = left + right;
                     break;
                  case "-":
                     result = left - right;
                     break;
               }
               tokens.splice(index - 1, 3, result);
            }
         }
         display = tokens[0].toString();
      } catch (error) {
         display = "error";
         console.error("Beräkningsfel:", error);
      }
   }

   function keyDown(e) {
      let val = e.target.value;
      if (val === "clear" || val === "ac") {
         display = "";
      } else if (val === "c") {
         display = display.slice(0, -1);
      } else if (Number(val) >= 0 && Number(val) < 10) {
         display += val;
      } else if (val === "comma") {
         display += ".";
      } else if (val === "enter") {
         calculate();
      } else if (val === "add") {
         display += " + ";
      } else if (val === "sub") {
         display += " - ";
      } else if (val === "mul") {
         display += " * ";
      } else if (val === "div") {
         display += " / ";
      }
   }
</script>

<h1>Welcome to Calculate-SvelteKit</h1>

<section id="kalk">
   <input type="text" value={display} disabled />
   <KeyBoard {keyDown} />
</section>

<style lang="scss">
   section#kalk {
      display: inline-block;
      border: 1px solid gray;
      position: relative;
      border-radius: 30px;
      input {
         font-size: 2rem;
         margin-bottom: 0.5rem;
         display: inline-block;
         border-radius: 30px;
         margin: 10px;
      }
   }
</style>
