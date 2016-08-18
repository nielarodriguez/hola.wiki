#include <iostream>
#include <string>
#include <map>
#include <vector>
using namespace std;
using std::string;
typedef map<int, string> dni_nombre;
typedef map <string, double, int> sistem;
int main(){
		cout<<"------------BIENVENIDO-------------"<<endl;
		cout << "Escriba su codigo de usuario para ingresar" << endl;
	int codigo;
	if (codigo==00110){
		cin>> codigo;
		if (codigo==00110){
	    cout<< "Ha iniciado como Maestro"<< endl;
	    
	}
	if (codigo==00110){
    cout <<"Introduzca la contraseña:" << endl;
	int contra;
	while (contra!='abcd'){
		int contra;
		cin>>contra;
		if (contra!='abcd'){
	    cout<< "contraseña incorrecta"<< endl;
	  }
   }
}
	}
		int contra;
	while (contra=='123456'){
	     cout<< "OPCION A). Cambiar contraseña" << endl;
	     cout<< "OPCION B). Agregar alumno y cargar notas" << endl;
	     cout<< "OPCION C). Visualizar estadisticas del grupo" << endl;
	     cout<< "OPCION D). Visualizar estadisticas de un solo alumno" << endl;
	     cout<< "OPCION E). Visualizar notas de todo los alumnos" << endl;
	     cout<< "OPCION F). Visualizar notas de un alumno" << endl;
	     cout<< "OPCION G). Cerrar programa" << endl;
		char opcion;
		cin>> opcion;
	
			switch (opcion){
	case 'a':// para cambiar contraseña
		cout<<"Cambiar contraseña"<<endl;
		cout<<"ingrese contraseña actual:"<<endl;
		string contra;
		cin>>contra;
		if(contra=="abcd"){
		cout<<"ingrese nueva contraseña:"<<endl;
		string cont;
		cin>>cont;
		if(cont!="abcd"){
		contra==cont; // despues que lee la nueva contraseña, guarda dentro la otra variable
		cout<<"Su contraseña ha sido actualizada"<<endl;
	}
}
		break;
				
	case 'b': //para agregar alumnos y cargar notas
		cout<<"Para agregar alumno y cargar notas, primero debe ingresar:"<<endl; 
		cout <<"Nombre del alumno:"<< endl;
		string nombre[1];
		cin >> nombre[1];
		cout << "Apellido:" << endl;
		string apellido[2];
		cin >> apellido[2];
		cout << "Cedula de identidad:" << endl;
		int cedula[3];
		cin>> cedula[3];
		
		cout << "Ya puede introducir las notas de "<< nombre << apellido << endl;
		cout << "" << endl;
		cout << " Nota numero 1- 10% " << endl;
		int notaa;
		cin >> notaa;
		int a[4];
		a[4]=notaa*10/100;
		cout << " Puntos obtenidos en la primera nota:" << a << endl;
		cout << "" << endl;
	
		cout << " Nota numero 2- 20% " << endl;
		int notab;
		cin  >> notab;
		int b[5];
		b[5]=notab*20/100;
		cout << "Puntos obtenidos en la segunda nota" << b << endl;
		cout << "" << endl;
	
		cout << " Nota numero 3- 15% " << endl;
		int notac;
		cin >> notac;
		int c[6];
		c[6]=notac*15/100;
		cout << " Puntos obtenidos en la tercera nota: " << c << endl;
		cout << "" << endl;
	
		cout << " Nota numero 4- 15% " << endl;
		int notad;
		cin >> notad;
		int d[7];
		d[7]=notad*15/100;
		cout << " Puntos obtenido en la cuarta nota: " << d << endl;
		cout << "" << endl;
	
		cout << " Nota numero 5- 20% " << endl;
		int notae;
		cin >> notae;
		int e[8];
		e[8]=notae*20/100;
		cout << " Puntos obtenido en la quinta nota: " << e << endl;
		cout << "" << endl;
	
		cout << " Nota numero 6- 20% " << endl;
		int notaf;
		cin >> notaf;
		int f[9];
		f[9]=notaf*20/100;
		cout << " Puntos obtenidos en la sexta nota: " << f << endl;
		cout << "" << endl;
		int nfinal[10];
		nfinal[10]=a[4]+b[5]+c[6]+d[7]+e[8]+f[9];
		cout << "La nota final del alumno "<< nombre[1] << apellido[2] << "fue: " << nfinal[10] << endl;
		}

			break;		
	case 'c':
		cout<<"Estadisticas del grupo de estudiantes"<<endl;
		break;
	case 'd':
		cout<<"Estadistica de un estudiante"<<endl;
		break;
	case 'e': //para notas de los alumnos
		cout<<"Notas de todos los alumnos"<<endl;
		for(sistem::iterator it=cedula.begin (); it!=cedula[3].end();++it){
			cedula[3]<< nombre[1]<< apellido[2]=it->first;
			a<< b<< c<< d<< e<< f<<=it->secont;
			nfinal=it->third;
			cout<< nombre << apellido << ":" <<a <<b <<c <<d <<e <<f <<"=" << nfinal <<endl;
		  }
		break;
	case'f': 
		cout<<"Notas de un alumno"<<endl;
			dni_nombre dn;
	int dni;
	cin>>dni;
	string nom;
	cin>>nom;
	while(dni!=0){
		dn[nom]=dni;
	}
	for(dni_nombre::iterator it=dn.begin(); it!=dn.end(); ++it){
		dni=it->first;
		nom=it->second;
		cout<<nom<<"("<<dni<<")"<<nfinal[10]=a[4]+b[5]+c[6]+d[7]+e[8]+f[9]<<endl; 
 }
	
		break;
	case 'g': 
		system ("cls");
		break;
	default: cout<<"opcion invalida"<<endl;
		break;
	}
				else if (codigo==0011){
    cout<< "Ha iniciado como Alumno"<< endl;
	cout <<"Introduzca la contraseña" << endl;
	int contr="";
	while (contr!="654321"){
		cin>> contr;
		if (contr!="654321"){
	    cout<< "contraseña incorrecta"<< endl;
	  }
    }	
  }
  
  while (contr=="654321"){
  	cout <<"OPCION A). Buscar alumno" << endl;
  	cout <<"OPCION B). Salir" << endl;
  	string op;
		cin>> op;
		if(op=="a"){
			for(sistema::iterator it=cedula.begin (); it!=cedula[3].end();++it){
			cedula[3]<< nombre[1]<< apellido[2]=it->first;
			a<< b<< c<< d<< e<< f<<=it->secont;
			nfinal=it->third;
			cout<< nombre << apellido << ":" <<a <<b <<c <<d <<e <<f <<"=" << nfinal <<endl;
		  }
		}
		else {
			system("cls");
		}
		}
}
	




