# tasks.provider

Allow that a component to add directly task. Should work with [tasks.type](https://github.com/edmathew/pa2015-tasks/wiki/Extension-Point-:-task.type-%5BEN%5D#taskstype) to gain more control over the task. The client can also define the action to be perform when a ClickEvent is raise in [PIDESCO](https://github.com/andre-santos-pt/pidesco).

***

## ITask

```Java
package pa.iscde.tasks.extensibility;

/**
 * Abstracts the Task concept
 * 
 */
public interface ITask {

	public String getPriority();

	public ITaskType getType();

	public String getMsg();

	public Integer getLineNo();

	public String getFileName();

	public String getAbsolutePath();
}
```

## ITaskProvider

```Java 
package pa.iscde.tasks.extensibility;

import java.util.List;

import pt.iscte.pidesco.javaeditor.service.JavaEditorServices;

public interface ITaskProvider {
	
	public List<ITask> getTasks(); 
	
	public void performAction(JavaEditorServices jes, ITask task);
}
```

***
## :white_check_mark:   Sample
```Java
import java.io.File;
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
                                //Use default icon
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
	public void performAction(pt.iscte.pidesco.javaeditor.service.JavaEditorServices jes, ITask task) {
		List<ITask> lst = this.getTasks();
		//get task to know information
		for (ITask tk : lst) {
			if(tk.equals(task)) {
				System.out.println(tk.getAbsolutePath());
				jes.openFile(new File(tk.getAbsolutePath()));
			}
		}
	}

}
```
