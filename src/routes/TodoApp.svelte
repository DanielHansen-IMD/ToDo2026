<script>
    import {onMount} from 'svelte';
    let todoItem = $state('');
    let todoList = $state([]);      
    let storedList;

    // Check and load from localStorage when the app first loads
    onMount(() => {
        storedList = localStorage.getItem('storedList');
        if (storedList) {
            todoList = JSON.parse(storedList);
        }
    })

    // Update localStorage any time a change is made to the list
    function updateStorage() {
        return storedList = localStorage.setItem('storedList', JSON.stringify(todoList));
    }

    // Add items
    function addItem(event) {
        // prevent form submission from destroying page
        event.preventDefault();

        // 'adding' the todoItem to todoList
        todoList = [...todoList, {
            text: todoItem,
            done: false
        }];

        // clear todoItem
        todoItem = '';
        updateStorage();
    }

    // Derived 'Done' list
    let doneList = $derived(todoList.filter(item => item.done));

    //$inspect(todoList);

    // Remove individual items
    function removeItem(index) {
        // remove the identified item from the todoList
        todoList.splice(index,1);
        updateStorage();
    }

    // Remove all done items
    function removeDone() {
        todoList = todoList.filter(item => !item.done);
        updateStorage();
    }

</script>


<form onsubmit={addItem}>
    <input type="text" name="todo-item" id="todo-item" bind:value={todoItem} >
    <button type="submit">Add Item</button>
</form>

<div class="todo-list">
    <ul>
        {#each todoList as item, index}
            {#if !item.done}
                <li>
                    <input type="checkbox" bind:checked={item.done} onchange={updateStorage}>
                    <span class:done={item.done}>{item.text}</span>
                    <button type="button" onclick={() => removeItem(index)}>x</button>
                </li>
            {/if}
        {/each}
    </ul>
</div>

{#if doneList.length > 0}
    <div class="done-list">
        <h2>Done Items</h2>
        <ul>
            {#each doneList as item, index}
                <li>{item.text}</li>
            {/each}
        </ul>
        <button type="button" onclick={removeDone}>Remove Done</button>
    </div>
{/if}


<style>
    ul {
        list-style: none;
        margin: 0;
        padding: 0;
    }
    .done {
        color: grey;
        text-decoration: line-through;
    }
</style>