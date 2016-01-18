# tasks.type

Allow that a component to add directly new type [#TYPE] de tarefas. The [encode](https://github.com/edmathew/pa2015-tasks/wiki/Task-Plugin-%5BEN%5D#task-encode) don't change. Can also define a icon associated with the type of task that was created.

A taskType must also provider a handling method (performAction) in order to define the action that will be performed 
when a task is selected in taskView.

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
## :white_check_mark:   Sample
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

:warning: _If InputStream is null, the Task Plugin will use the default icon._