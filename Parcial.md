public class ParcialJJCR {

    static String bdPPL[][] = {{"PPL1", "18", "Robo", "2"}, {"PPL2", "19", "Robo", "1.5"},
    {"PPL3", "20", "Otros", "1"}, {"PPL4", "30", "Homicid", "15"},
    {"PPL5", "32", "Narco", "25"}, {"PPL6", "40", "Narco", "25"},
    {"PPL7", "32", "Narco", "25"}};

    public static void main(String[] args) {
        String bdPPLResultados[][] = new String[bdPPL.length][bdPPL[0].length + 2];
        System.out.println("NOMBRE\tEDAD\tDELITO\tCONDENA");
        System.out.println(sumaPPL(bdPPL));
        System.out.println("NOMBRE\tEDAD\tDELITO\tCONDENA\tCLASSIF\tPABELLON");
        System.out.println(sumaPPL(bdPPLResultados));
        System.out.println("El promedio de edad es: " + edadPromPPL(bdPPLResultados));

    }

    public static double edadPromPPL(String bdPPLResultados[][]) {
        double sumatoria = 0, prom = 0;
        for (int i = 0; i < bdPPLResultados.length; i++) {
            sumatoria += Double.valueOf(bdPPLResultados[i][1]);
        }
        prom = sumatoria / bdPPLResultados.length;
        return prom;

    }

    public static void clasificacionPPL(String bdPPLResultados[][]) {
        for (int i = 0; i < 10; i++) {
            switch (bdPPLResultados[i][2]) {
                case "Narco":
                    bdPPLResultados[i][4] = "A";
                    bdPPLResultados[i][5] = "AltaP";
                    break;
                case "Robo":
                    bdPPLResultados[i][4] = "C";
                    bdPPLResultados[i][5] = "MedP";
                    break;
                case "Otro":
                    bdPPLResultados[i][4] = "C";
                    bdPPLResultados[i][5] = "BajaP";
                    break;
                case "Homicid":
                    bdPPLResultados[i][4] = "B";
                    bdPPLResultados[i][5] = "AltaP";
                    break;
            }
        }
    }

    public static String sumaPPL(String bdPPL[][]) {
        String PPLPresentar = "";
        for (int i = 0; i < bdPPL.length; i++) {
            for (int j = 0; j < bdPPL[0].length; j++) {
                PPLPresentar += bdPPL[i][j] + "\t";
            }
            PPLPresentar += "\n";
        }
        return PPLPresentar;
    }

    public static void copiabdPPL(String bdPPL[][], String bdPPLFinal[][]) {
        String PPLPresentar = " ";
        for (int i = 0; i < bdPPL.length; i++) {
            for (int j = 0; j < bdPPL[0].length; j++) {
                bdPPLFinal[i][j] = bdPPL[i][j];
            }
        }
    }
}
