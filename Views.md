Views in this application utilize the Smarty templating engine and are located in the /Views directory. Smarty provides a robust way to separate PHP logic from presentation, allowing for cleaner and more maintainable code.

## Directory Structure
All view files (`*.tpl`) are stored in the `/Views directory`.

## Example View File (`hello.tpl`)
```smarty
<h1>{$language['hello']}</h1>


{if SQL_DEBUG}
    {$SQL_DEBUG_HTML}
{/if}

```

### [Documentation](https://www.smarty.net/documentation)
