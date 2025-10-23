<script>
    import { goto } from '$app/navigation';

    function test() { 
       console.log('goto');
       goto('/hello');
    }
</script>

<a onclick={test}>Click me to get error</a>