# Task Plugin

Component with a intuitive interface to [PIDESCO](https://github.com/andre-santos-pt/pidesco) that allow to view tasks that are related to software development.

When a comment with a specific encoding, the Task Plugin will convert that comment into a task and add it to a visual component of IDE. The table with tasks have a event that allow to open the file where that task is located.

The **Task Plugin** allow to extend his functionality.  For that you should read : [How to Integrate Extensions](https://github.com/andre-santos-pt/pidesco/wiki/Extension-points----how-to#integrate-extensions)

***
![pidesco.tasks](https://www.dropbox.com/s/jnvstozek4ysdjy/ss_pidesco_task.png?dl=1)
***
## Task Encode

Encode : **_#TYPE,PRIORITY (MSG)_**

* [#TYPE] - Define the type of task. By default can be : **BUG, ANALISYS ou REFACTOR**.

* [PRIORITY] - Define a priority of the task. Values : **HIGH, MEDIUM ou LOW**.

* [MSG] - Describe the message for a task.

_Warning : All fields of encode are mandatory_

### :white_check_mark: Sample

```Java
   /*
   * This class controls all aspects of the application's execution
   * #ANALISYS,LOW (Startup performance)
   */
public class Application implements IApplication {
	// #BUG,MEDIUM (Null Pointer) 
	public Object start(IApplicationContext context) {
		Display display = PlatformUI.createDisplay();
		try {
			int returnCode = PlatformUI.createAndRunWorkbench(display, new ApplicationWorkbenchAdvisor());
			if (returnCode == PlatformUI.RETURN_RESTART) {
				return IApplication.EXIT_RESTART;
			}
			return IApplication.EXIT_OK;
		} finally {
			display.dispose();
		}
	}
```

***

## ITask Interface

One task must fulfil the ITask contract.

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
