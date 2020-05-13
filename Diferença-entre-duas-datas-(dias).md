string dataInicial = “01/01/2017”;
string dataFinal = “31/01/2017”;
TimeSpan date = Convert.ToDateTime(dataFinal) – Convert.ToDateTime(dataInicial);
int Dias = date.Days;
MessageBox.Show(“Diferença entre as datas são: “+Dias.ToString());