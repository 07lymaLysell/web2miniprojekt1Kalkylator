<script>
  export let keyDown;
</script>


<section id="keyboard">
  <button type="button" value="7" onclick={keyDown}>7</button>
  <button type="button" value="8" onclick={keyDown}>8</button>
  <button type="button" value="9" onclick={keyDown}>9</button>
  <button type="button" value="add" onclick={keyDown}>+</button>



  <button type="button" value="4" onclick={keyDown}>4</button>
  <button type="button" value="5" onclick={keyDown}>5</button>
  <button type="button" value="6" onclick={keyDown}>6</button>
  <button type="button" value="sub" onclick={keyDown}>-</button>


  <button type="button" value="1" onclick={keyDown}>1</button>
  <button type="button" value="2" onclick={keyDown}>2</button>
  <button type="button" value="3" onclick={keyDown}>3</button>
  <button type="button" value="mul" onclick={keyDown}>x</button>

  <button type="button" value="comma" onclick={keyDown}>,</button>
  <button type="button"value="0" onclick={keyDown}>0</button>
  <button type="button"value="enter" onclick={keyDown}>=</button>
  <button type="button" value="div" onclick={keyDown}>/</button>   

  <button id="clear" type="button"  value="clear" onclick={keyDown}>Clear</button>

</section>



<style lang="scss">
  section {
    display: grid;
    grid-template-rows: repeat(5, 1fr);
    grid-template-columns: repeat(4, 1fr);
    gap: 0.5rem;
    margin: 0 2px;
    border


    button {
      font-size: 1.5rem;
      font-weight: bold;
      height: 5rem;
      border-radius: 20px;
    }
    #clear {
      grid-column: 1 / -1; 
      height: 5rem;
    }
  }

</style>
