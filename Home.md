import java.io.EOFException;
import java.io.IOException;
import java.io.RandomAccessFile;
import java.util.*;





public class funcionario {

	private static class Funcionario {

		public String nomeFuncionario;
		public String cpf;
		public float telefone;
		public String rua;
		public int numero;
		public String bairro;
		public String cidade;
		public String estado;

	}

	public static Scanner leia = new Scanner(System.in);

	public static void main(String[] args) {

		int menu;
        
		
		
		do {


			System.out.println("==== MENU ====");
			System.out.println("1 - Cadastrar Funcionários");
			System.out.println("2 - Alterar funcionários");
			System.out.println("0 - Sair");
			menu = leia.nextInt();

			switch (menu) {

			case 1:

				cadastrarFuncionario();
				break;

			case 2: 

                alterarDadosFuncionario();
				
				break;


			default:

				break;


			}

		} while (menu != 0);		


	}


	public static void cadastrarFuncionario () {

		char continuarCadastro = ' ';

		do {	


			RandomAccessFile arqFuncionario;
			Funcionario regFuncionario = new Funcionario();


			System.out.println("==========EMPRESA FUMEC==============");

			System.out.println("Cadastro de colaboradores\nNome do funcionário: ");

			regFuncionario.nomeFuncionario = leia.next();

			System.out.println("Digite o CPF do funcionário " + regFuncionario.nomeFuncionario + ":");

			regFuncionario.cpf = leia.next();

			System.out.println("Digite o telefone do funcionário " + regFuncionario.nomeFuncionario + ":");

			regFuncionario.telefone = leia.nextFloat();

			System.out.println("Digite o nome da rua do funcionário " + regFuncionario.nomeFuncionario + ":");

			regFuncionario.rua = leia.next();

			System.out.println("Digite o numero da casa/apartamento do funcionário " + regFuncionario.nomeFuncionario + ":");

			regFuncionario.numero = leia.nextInt();

			System.out.println("Digite o bairro do funcionário " + regFuncionario.nomeFuncionario + ":");

			regFuncionario.bairro = leia.next();

			System.out.println("Digite a cidade do funcionário " + regFuncionario.nomeFuncionario + ":");

			regFuncionario.cidade = leia.next();

			System.out.println("Digite o estado do funcionário " + regFuncionario.nomeFuncionario + ":");

			regFuncionario.estado = leia.next();


			try {

				arqFuncionario = new RandomAccessFile("FUN.DAT", "rw");
				arqFuncionario.seek(arqFuncionario.length());


				arqFuncionario.writeUTF(regFuncionario.nomeFuncionario);
				arqFuncionario.writeUTF(regFuncionario.cpf);
				arqFuncionario.writeFloat(regFuncionario.telefone);
				arqFuncionario.writeUTF(regFuncionario.rua);
				arqFuncionario.writeInt(regFuncionario.numero);
				arqFuncionario.writeUTF(regFuncionario.bairro);
				arqFuncionario.writeUTF(regFuncionario.cidade);
				arqFuncionario.writeUTF(regFuncionario.estado);




			} catch (IOException e) {

				System.out.println("Arquivo não pode ser aberto - Programa será finalizado!");
				System.exit(0);

			}

			System.out.println("Deseja continuar cadastrando funcionários?\nS - Sim\nN - Não ");
			continuarCadastro = leia.next().charAt(0);

		} while (continuarCadastro == 'S');

	}


	public static void alterarDadosFuncionario () {


		RandomAccessFile arqFuncionario;
		Funcionario regFuncionario = new Funcionario ();
		Funcionario novoFuncionario = new Funcionario ();
		boolean encontrou = false;
		String cpfChave;
		long posicaoRegistro = 0;
		System.out.println("Alteração de dados.\nDigite o CPF do funcionário: ");
		


		do {
             
			cpfChave = leia.next();

			try {

				
				arqFuncionario = new RandomAccessFile("FUN.DAT", "rw");



				while (true) {

					posicaoRegistro = arqFuncionario.getFilePointer(); // guarda a posição inicial do registro a ser alterado

					regFuncionario.nomeFuncionario = arqFuncionario.readUTF();
					regFuncionario.cpf = arqFuncionario.readUTF();
					regFuncionario.telefone = arqFuncionario.readFloat();
					regFuncionario.rua = arqFuncionario.readUTF();
					regFuncionario.numero = arqFuncionario.readInt();
					regFuncionario.bairro = arqFuncionario.readUTF();
					regFuncionario.cidade = arqFuncionario.readUTF();
					regFuncionario.estado = arqFuncionario.readUTF();


					if (cpfChave.equals(regFuncionario.cpf)) {
						
						System.out.println("Tá aq");

						encontrou = true;

					}

				}

			} catch (EOFException e) {

				
				System.out.println("Funcionário não encontrado");
				encontrou = false;	

			} catch (IOException e) {
				System.out.println("Arquivo não encontrado - Programa será finalizado!");
				System.exit(0);


			}
			
		} while (! encontrou); 

        
        
        }

	

}
