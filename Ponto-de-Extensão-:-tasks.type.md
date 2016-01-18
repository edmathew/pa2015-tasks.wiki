# tasks.type

Permite que um componente possa adicionar novos tipos [#TYPE] de tarefas. A [codificação](https://github.com/edmathew/pa2015-tasks/wiki/Task-Plugin-%5BPT%5D#codifica%C3%A7%C3%A3o-task) de uma tarefa não se altera. Também poderá definir o ícone associado ao tipo de tarefa que criou. 

Também deverá definir um método de acção (performAction) que será utilizado quando uma tarefa é seleccionada na taskView.

***


## ITaskType

```Java
package pa.iscde.tasks.extensibility;

import java.io.InputStream;

/**
 * Represents a Task Type that can be used by Tasks.
 *
 */
public interface ITaskType {

    /**
     * A display representation of the TaskType. This is the name that will be
     * showed in the Type Cell.
     * 
     * @return String (non-null)
     */
    public String getType();

    /**
     * A Stream that contains a icon image for the Type.
     * 
     * @return InputStream (if null is return then the default image is used)
     */
    public InputStream getIconStream();

    /**
     * Define action to be perform in ITask task
     * 
     * @param task ITask where action will be perform
     */
    public void performAction(ITask task);
}
```


***
## :white_check_mark:   Exemplo de implementação
```Java
import java.io.InputStream;

import pa.iscde.tasks.extensibility.ITaskType;

public class TestTask implements ITaskType {

    @Override
    public String getType() {
        return "TEST";
    }

    @Override
    public InputStream getIconStream() {
        //Get path to image
        String path = "/icon/icon.png";
        InputStream istream = getClass().getResourceAsStream(path);
        return istream;
    }

    @Override
    public void performAction(ITask task) {
        System.out.println("Executing code from test type");
    }
}
```

:warning: _Se InputStream for null, o Task Plugin irá adicionar o ícone de defeito._