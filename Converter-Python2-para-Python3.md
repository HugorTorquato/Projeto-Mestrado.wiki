# Definição do que foi feito
Foi usado a lib 2to3, que no caso só pediu para colocar o caminho do script e depois o caminho dos arquivos .py que estavam na versão 2. Lembrar do "-w" para reescrever os arquivos.

Segue o link:https://www.youtube.com/watch?v=8qxKYnAsNuU

Comando : python <Caminho para o script 2to3.py> -w <Pasta para ser convertida>

# Resultado do cmd

Microsoft Windows [versão 10.0.19041.985]
(c) Microsoft Corporation. Todos os direitos reservados.

C:\Program Files (x86)\Python38-32\Tools\scripts>python 2to3.py C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\
RefactoringTool: Skipping optional fixer: buffer
RefactoringTool: Skipping optional fixer: idioms
RefactoringTool: Skipping optional fixer: set_literal
RefactoringTool: Skipping optional fixer: ws_comma
RefactoringTool: Refactored C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Definitions.py
--- C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Definitions.py (original)
+++ C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Definitions.py (refactored)
@@ -39,7 +39,7 @@

         # Iniciar o Objeto DSS
         if self.dssObj.Start(0) == False:
-            print "Problemas em iniciar o OpenDSS"
+            print("Problemas em iniciar o OpenDSS")
         else:
             # Criar variáveis paras as principais interfaces
             self.dssText = self.dssObj.Text
RefactoringTool: Refactored C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\FunctionsSecond.py
--- C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\FunctionsSecond.py     (original)
+++ C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\FunctionsSecond.py     (refactored)
@@ -66,7 +66,7 @@

 def Salvar_Dados_Tensao():

-    Escrever = pd.ExcelWriter("C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Debug\Debug.xlsx")
+    Escrever = pd.ExcelWriter("C:\\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Debug\Debug.xlsx")

     DF_Tensao_A.to_excel(Escrever, 'DF_Tensao_A', index=False)
     DF_Tensao_B.to_excel(Escrever, 'DF_Tensao_B', index=False)
RefactoringTool: Refactored C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Geradores.py
--- C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Geradores.py   (original)
+++ C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Geradores.py   (refactored)
@@ -18,8 +18,8 @@

     for i in range(Num_GDs):
         Rede.dssText.Command = "New LoadShape._GD_" + str(i + 1) + " npts=" + str(STEPS) + " sinterval=1 " \
-              "pmult=(file=C:\Users\hugo1\Desktop\Rede_03\LoadShapeGeradores\P_GD_" + str(i + 1) + ".txt) " \
-              "qmult=(file=C:\Users\hugo1\Desktop\Rede_03\LoadShapeGeradores\Q_GD_" + str(i + 1) + ".txt)"
+              "pmult=(file=C:\\Users\hugo1\Desktop\Rede_03\LoadShapeGeradores\P_GD_" + str(i + 1) + ".txt) " \
+              "qmult=(file=C:\\Users\hugo1\Desktop\Rede_03\LoadShapeGeradores\Q_GD_" + str(i + 1) + ".txt)"

     [Create_GD(Rede, 'Hugo_' + str(i), Pot_GD, 0, '_GD_' + str(i + 1)) for i in range(Num_GDs)]

@@ -51,7 +51,7 @@
                            " kVAr=" + str(kvar + 0.001) + " model=1" +\
                            " daily=" + str(LoadShape)

-    print DF_Geradores.head()
+    print(DF_Geradores.head())

 def Fase2String(STRING):

RefactoringTool: Refactored C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\LevantarDados.py
--- C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\LevantarDados.py       (original)
+++ C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\LevantarDados.py       (refactored)
@@ -53,12 +53,12 @@
         Rmatrix.append(Rede.dssLines.Rmatrix)


-        print Rede.dssLines.Properties
+        print(Rede.dssLines.Properties)
         a = Rede.dssLines.Rmatrix
-        print linha
-        print "hugo"
-        print Rede.dssLines.Name
-        print Rmatrix[-1]
+        print(linha)
+        print("hugo")
+        print(Rede.dssLines.Name)
+        print(Rmatrix[-1])
         pause()

     for linha in Nome:
@@ -84,10 +84,10 @@
         TotalCust.append(Rede.dssLines.TotalCust)

         a = Rede.dssLines.Rmatrix
-        print linha
-        print a
-        print Rede.dssLines.Name
-        print Rmatrix[-1]
+        print(linha)
+        print(a)
+        print(Rede.dssLines.Name)
+        print(Rmatrix[-1])
         pause()

     Geo_Rede.insert(0, 'Nomes', Nome)
@@ -102,7 +102,7 @@
     Geo_Rede.insert(17, 'NumCust', NumCust), Geo_Rede.insert(18, 'Phases', Phases)
     Geo_Rede.insert(19, 'Spacing', Spacing), Geo_Rede.insert(20, 'Xmatrix', Xmatrix)

-    print Geo_Rede.head()
+    print(Geo_Rede.head())

 def Dados_Load(Rede):

@@ -152,7 +152,7 @@
     Load_Rede.insert(12, 'Vminnorm', Vminnorm), Load_Rede.insert(13, 'Vminpu', Vminpu), Load_Rede.insert(14, 'Xneut', Xneut)
     Load_Rede.insert(15, 'Bus', Bus1), Load_Rede.insert(16, 'Phases', Phases)

-    print Load_Rede.head()
+    print(Load_Rede.head())

 def Dados_LoadShapes(Rede):

@@ -186,7 +186,7 @@
     LoadShape_Rede.insert(6, 'Sinterval', Sinterval), LoadShape_Rede.insert(7, 'TimeArray', TimeArray)
     LoadShape_Rede.insert(8, 'UseActual', UseActual)

-    print LoadShape_Rede.head()
+    print(LoadShape_Rede.head())

 def Dados_Transformers(Rede):

@@ -240,13 +240,13 @@
     Transformers_Rede.insert(14, 'Xht', Xht), Transformers_Rede.insert(15, 'Xlt', Xlt)
     Transformers_Rede.insert(16, 'Xneut', Xneut)

-    print Transformers_Rede.head()
+    print(Transformers_Rede.head())



 def ToExcel():

-    Escrever = pd.ExcelWriter("C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\ToExcel.xlsx")
+    Escrever = pd.ExcelWriter("C:\\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\ToExcel.xlsx")

     Geo_Rede.to_excel(Escrever, 'Dados Linha', index=False)
     Load_Rede.to_excel(Escrever, 'Dados Cargas', index=False)
RefactoringTool: Refactored C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Princ.py
--- C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Princ.py       (original)
+++ C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Princ.py       (refactored)
@@ -5,7 +5,7 @@
 import time

 if __name__ == "__main__":
-    print u"""Autor: Hugo Torquato \nData: 24/01/2020 \nE-mail: hugortorquato@gmail.com \n"""
+    print("""Autor: Hugo Torquato \nData: 24/01/2020 \nE-mail: hugortorquato@gmail.com \n""")

     from Definitions import *
     from SistemFunctions import *
@@ -16,7 +16,7 @@
     sqlalchemyVersion()
     time.sleep(1000)

-    Rede = DSS("C:\Users\hugo1\Desktop\Rede_03\_trafo3\Master.dss")
+    Rede = DSS("C:\\Users\hugo1\Desktop\Rede_03\_trafo3\Master.dss")

     Version(Rede), Compila_DSS(Rede), Inicializa(Rede)

RefactoringTool: Refactored C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\SistemFunctions.py
--- C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\SistemFunctions.py     (original)
+++ C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\SistemFunctions.py     (refactored)
@@ -24,7 +24,7 @@


 def Version(Rede):
-    print Rede.dssObj.Version
+    print(Rede.dssObj.Version)

 def Compila_DSS(Rede):
     Rede.dssObj.ClearALL()
@@ -92,13 +92,13 @@

         Nummero_Simulacoes += 1
         Pot_GD += 2
-        print '-----------------------------------------------------'
-        print max(DF_Tensao_A.set_index('Barras').max().values)
-        print min(DF_Tensao_A.set_index('Barras').min().values)
-        print '-----------------------------------------------------'
+        print('-----------------------------------------------------')
+        print(max(DF_Tensao_A.set_index('Barras').max().values))
+        print(min(DF_Tensao_A.set_index('Barras').min().values))
+        print('-----------------------------------------------------')

-    print DF_Tensao_A
-    print 'Número de Simulações : ' + str(Nummero_Simulacoes) + ' Pot GDs : ' + str(Pot_GD)
+    print(DF_Tensao_A)
+    print('Número de Simulações : ' + str(Nummero_Simulacoes) + ' Pot GDs : ' + str(Pot_GD))

     # Feature:
     # -> Colocar o cálculo da pertinência triangular aqui, para acontecer logo depois que tiver a violação
RefactoringTool: Files that need to be modified:
RefactoringTool: C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Definitions.py
RefactoringTool: C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\FunctionsSecond.py
RefactoringTool: C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Geradores.py
RefactoringTool: C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\LevantarDados.py
RefactoringTool: C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\Princ.py
RefactoringTool: C:\Users\hugo1\Desktop\Projeto_Rede_Fornecida\Python\SistemFunctions.py

C:\Program Files (x86)\Python38-32\Tools\scripts>