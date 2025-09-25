<h1>Welcome to Calculate-SvelteKit</h1>

<script>
   import KeyBoard from '$lib/components/KeyBoard.svelte';

   let display = $state("");
   function keyDown(e){
       let val = e.target.value; // Knappens value-värde
       if(val === "ac"){
           display = "";
       }else if(val === "c"){
           display = display.slice(0, -1);
       }else if(Number(val) >= 0 && Number(val) <10 ){
           display += val;
       }
    }
</script>
