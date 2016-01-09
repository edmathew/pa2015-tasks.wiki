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