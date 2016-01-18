# tasks.provider

Permite que um componente possa adicionar directamente tarefas. Pode ser conjugado com o [tasks.type](https://github.com/edmathew/pa2015-tasks/wiki/Ponto-de-Extens%C3%A3o-:-tasks.type#taskstype) para conferir mais controlo sobre a tarefa. O cliente pode ainda definir a acção que será efectuada quando é invocado o ClickEvent da tabela TASKS no [PIDESCO](https://github.com/andre-santos-pt/pidesco).


***

## ITask

```Java
package pa.iscde.tasks.extensibility;

/**
 * Represents a Task
 * 
 */
public interface ITask {
	
	
	/**
	 * Get the Priority for one task.
	 * 
	 * @return String (non-null)
	 */
	public String getPriority();

	/**
	 * Define the type to one task.
	 * 
	 * @return ITaskType (non-null)
	 */
	public ITaskType getType();
	

	/**
	 * Get message that will be part of the task
	 * 
	 * @return String (non-null)
	 */
	public String getMsg();

	/**
	 * Get the number line where is located the task.
	 * If the task doesn't is text based, return 0.
	 * @return Integer (not-null)
	 */
	public Integer getLineNo();

	/**
	 * Get the file where is located the task
	 * If the task doesn't is text based, return 0.
	 * 
	 * @return String (non-null)
	 */
	public String getFileName();

	/**
	 * Get the absolute path to file where is located the task
	 * 
	 * @return String (non-null)
	 */
	public String getAbsolutePath();
}
```

## ITaskProvider

```Java 
package pa.iscde.tasks.extensibility;

import java.util.List;

public interface ITaskProvider {
	
	/**
	 * Return the Provider Name
	 * 
	 * @return String (non-null)
	 */
	public String getProviderName();
	
	/**
	 * Get a list of task from the Provider
	 * 
	 * @return List<ITask> (non-null)
	 */
	public List<ITask> getTasks();
}
```

***
## :white_check_mark:   Exemplo de implementação
```Java
import java.io.InputStream;
import java.util.ArrayList;
import java.util.List;

import pa.iscde.tasks.extensibility.ITask;
import pa.iscde.tasks.extensibility.ITaskProvider;
import pa.iscde.tasks.extensibility.ITaskType;

public class TestProvider implements ITaskProvider {

    private class TaskTest implements ITask {

        @Override
        public String getPriority() {
            return "HIGH";
        }

        @Override
        public ITaskType getType() {
            return new ITaskType() {

                @Override
                public String getType() {
                    return "NEWS";
                }

                @Override
                public InputStream getIconStream() {
                    // TODO Auto-generated method stub
                    return null;
                }
            };
        }

        @Override
        public String getMsg() {
            return "A task from a provider";
        }

        @Override
        public Integer getLineNo() {
            return 30;
        }

        @Override
        public String getFileName() {
            return "file";
        }

        @Override
        public String getAbsolutePath() {
            return "./plugin.xml";
        }

    }

    @Override
    public List<ITask> getTasks() {
        final ArrayList<ITask> tasks = new ArrayList<>();
        tasks.add(new TaskTest());
        return tasks;
    }


    @Override
    public String getProviderName() {
        return "pa.provider.test";
    }
}
```
