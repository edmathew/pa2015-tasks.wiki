# Task Plugin

Componente com uma interface intuitiva para o [PIDESCO](https://github.com/andre-santos-pt/pidesco) que permite controlar as tarefas relacionadas com o desenvolvimento de software. 

Ao ser introduzido um comentário com uma codificação própria, o Task irá converte esse comentário numa tarefa e adiciona-la a componente visual do IDE. A tabela com as tarefas tem um evento que permite abrir automaticamente o ficheiro  onde está localizado a tarefa.

O **Task Plugin** permite efectuar a extensão da sua funcionalidade. Para tal deverá ler : [Integrar um ponto de extensão](https://github.com/andre-santos-pt/pidesco/wiki/Extension-points----how-to#integrate-extensions)


***
![pidesco.tasks](https://www.dropbox.com/s/jnvstozek4ysdjy/ss_pidesco_task.png?dl=1)
***
## Codificação Task

Uma tarefa é caracterizada por : **_#TYPE,PRIORITY (MSG)_**

* [#TYPE] - Define o tipo de tarefa. Por defeito pode ser do tipo : **BUG, ANALISYS ou REFACTOR**.

* [PRIORITY] - Define a perioridade da tarefa. Valores possíveis : **HIGH, MEDIUM ou LOW**.

* [MSG] - Mensagem que descreve a tarefa.

_Atenção : Todos os campos são obrigatórios_

### :white_check_mark: Exemplo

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

Uma tarefa deve cumprir o contrato definido em ITask.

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
	 * If the task is not text based, return 0.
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