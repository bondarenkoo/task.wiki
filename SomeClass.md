Класс отображает сообщения. 
Класс содержит 3 поля:

        private static Logger log1 = Logger.getLogger(Launcher.class.getName());
	private static Logger log2 = Logger.getLogger(GenXlsToDoc.class.getName());
	private static Logger log3 = Logger.getLogger(GenXlsxToDocx.class.getName());

Класс содержит 9 методов:

        public void laucnherLog() {
		System.out.println("Please, input format 'xls' or 'xlsx'");
		log1.info("Это информационное сообщение!");
	}
	public void launcherError(){
		log1.severe("Это сообщение ошибки");
	}

	public void pathToXls() {
		System.out.println("Input path to excel file");
		log2.info("Это информационное сообщение!");
	}
	
	public void pathToDoc(){
		System.out.println("Input path to world file");
		log2.info("Это информационное сообщение!");
	}
	
	public void CheckContains(){
		log2.severe("Это сообщение ошибки");
	}
	
	public void createDoc(){
		System.out.println("Generation is successful. file created on disk C");
		log2.info("Это информационное сообщение!");
	}
	
	public void pathToXlsx() {
		System.out.println("Input path to excel file");
		log3.info("Это информационное сообщение!");
	}
	
	public void pathToDocx(){
		System.out.println("Input path to world file");
		log3.info("Это информационное сообщение!");
	}
	
	public void createDocx(){
		System.out.println("Generation is successful. file created on disk C");
		log3.info("Это информационное сообщение!");
	}


