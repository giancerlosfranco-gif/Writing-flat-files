# Writing-flat-files
package flat_file;
import java.io.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;


public class flat_file {
	
	//Class to represent a record in a fixed-width file
	 public static class FixedWidthRecord {
	        private String[] values;
	        
	        public FixedWidthRecord(int numfields) {
	            this.values = new String[numfields];
	        }
	        
	        public void setValor(int indice, String value) {
	            if (indice >= 0 && indice < values.length) {
	            	values[indice] = value;
	            }
	        }
	        
	        public String getValor(int indice) {
	            if (indice >= 0 && indice < values.length) {
	                return values[indice];
	            }
	            return null;
	        }
	    }

	 //Class to define the format of a field
	 public static class fieldformat {
	        public String name;
	        public int length;
	        
	        public fieldformat(String name, int length) {
	            this.name = name;
	            this.length = length;

	        }
	        }
	 /**
	  * Adds content to the end of an existing file
	  * @param path File path
	  * @param content Text to append
	  * @throws IOException If there is an input/output error
	  */
	 
	 public static void appendToFile(String path, String content) throws IOException {
		    try (BufferedWriter writer = new BufferedWriter(new FileWriter(path, true))) {
		        writer.write(content);
		        writer.newLine();
		        System.out.println("Content appended to: " + path);
		    }
		}
	 /**
	  * Writes multiple lines to a file
	  * @param path File path
	  * @param lines List of lines to write
	  * @throws IOException If an I/O error occurs
	  */
	 /**
	  * Writes multiple lines to a file
	  * @param path File path
	  * @param lines List of lines to write
	  * @throws IOException If an I/O error occurs
	  */
	 public static void writeLines(String path, List<String> lines) throws IOException {
	     Path file = Paths.get(path);
	     Files.write(file, lines, StandardCharsets.UTF_8);
	     System.out.println(lines.size() + " lines written to: " + path);
	 }

	 /**
	  * Writes data in CSV format
	  * @param path File path
	  * @param data List of arrays with the data (each array is a row)
	  * @param separator Separator character (e.g., ",", ";", "|")
	  * @throws IOException If an I/O error occurs
	  */
	 public static void writeCSV(String path, List<String[]> data, String separator) throws IOException {
	     try (BufferedWriter writer = new BufferedWriter(new FileWriter(path))) {
	         for (String[] row : data) {
	             writer.write(String.join(separator, row));
	             writer.newLine();
	         }
	         System.out.println("CSV file created: " + path + " with " + data.size() + " rows");
	     }
	 }
	 /**
	  * Writes a fixed-width file
	  * @param path File path
	  * @param records List of records with the data
	  * @param formats Field definitions (order and length)
	  * @throws IOException If an I/O error occurs
	  */
	 public static void writeFixedWidth(String path, List<FixedWidthRecord> records, 
	                                    List<fieldformat> formats) throws IOException {
	     try (BufferedWriter writer = new BufferedWriter(new FileWriter(path))) {
	         for (FixedWidthRecord record : records) {
	             StringBuilder line = new StringBuilder();
	             for (int i = 0; i < formats.size(); i++) {
	            	 fieldformat format = formats.get(i);
	                 String value = record.getValor(i);
	                 if (value == null) value = "";
	                 
	                 if (value.length() > format.length) {
	                     value = value.substring(0, format.length);
	                 } else {
	                     value = String.format("%-" + format.length + "s", value);
	                 }
	                 line.append(value);
	             }
	             writer.write(line.toString());
	             writer.newLine();
	         }
	         System.out.println("Fixed-width file created: " + path);
	     }
	 }
	
	 //reading methods
	 /**
	  * Reads all content from a file
	  * @param path File path
	  * @return Complete file content
	  * @throws IOException If an I/O error occurs
	  */
	 public static String readFile(String path) throws IOException {
	     StringBuilder content = new StringBuilder();
	     try (BufferedReader reader = new BufferedReader(new FileReader(path))) {
	         String line;
	         while ((line = reader.readLine()) != null) {
	             content.append(line).append("\n");
	         }
	     }
	     return content.toString();
	 }

	 /**
	  * Reads a file line by line
	  * @param path File path
	  * @return List of lines from the file
	  * @throws IOException If an I/O error occurs
	  */
	 public static List<String> readLines(String path) throws IOException {
	     return Files.readAllLines(Paths.get(path), StandardCharsets.UTF_8);
	 }

	 /**
	  * Reads a CSV file
	  * @param path File path
	  * @param separator Separator character
	  * @return List of arrays with the data
	  * @throws IOException If an I/O error occurs
	  */
	 public static List<String[]> readCSV(String path, String separator) throws IOException {
	     List<String[]> data = new ArrayList<>();
	     try (BufferedReader reader = new BufferedReader(new FileReader(path))) {
	         String line;
	         while ((line = reader.readLine()) != null) {
	             String[] fields = line.split(separator);
	             data.add(fields);
	         }
	     }
	     return data;
	 }
	 //main method with examples
	 public static void main(String[] args) {
		    try {
		        System.out.println("=== FLAT FILE HANDLING DEMONSTRATION ===\n");
		        
		        // 1. write simple file
		        System.out.println("1. writing simple file:");
		        writeFile("example_simple.txt",
		            "this is an example file\ncreated with FlatFileUtil");
		        
		        // 2. append content
		        System.out.println("\n2. appending content:");
		        appendToFile("example_simple.txt", 
		            "this line was added later");
		        
		        // 3. write multiple lines
		        System.out.println("\n3. writing multiple lines:");
		        List<String> lines = Arrays.asList(
		            "first line of the file",
		            "second line of the file", 
		            "third line of the file"
		        );
		        writeLines("example_lines.txt", lines);
		        
		        // 4. create csv file
		        System.out.println("\n4. creating csv file:");
		        List<String[]> csvData = new ArrayList<>();
		        csvData.add(new String[]{"name", "age", "city", "profession"});
		        csvData.add(new String[]{"juan perez", "28", "madrid", "engineer"});
		        csvData.add(new String[]{"maria garcia", "32", "barcelona", "doctor"});
		        csvData.add(new String[]{"carlos lopez", "25", "valencia", "lawyer"});
		        csvData.add(new String[]{"ana martinez", "35", "sevilla", "architect"});
		        
		        writeCSV("example_data.csv", csvData, ",");
		        
		        // 5. create fixed-width file
		        System.out.println("\n5. creating fixed-width file:");
		        
		        List<fieldformat> formats = new ArrayList<>();
		        formats.add(new fieldformat("name", 20));
		        formats.add(new fieldformat("age", 3));
		        formats.add(new fieldformat("city", 15));
		        
		        List<FixedWidthRecord> records = new ArrayList<>();
		        
		        FixedWidthRecord rec1 = new FixedWidthRecord(3);
		        rec1.setValor(0, "juan perez");
		        rec1.setValor(1, "28");
		        rec1.setValor(2, "madrid");
		        records.add(rec1);
		        
		        FixedWidthRecord rec2 = new FixedWidthRecord(3);
		        rec2.setValor(0, "maria garcia");
		        rec2.setValor(1, "32");
		        rec2.setValor(2, "barcelona");
		        records.add(rec2);
		        
		        writeFixedWidth("example_fixed_width.txt", records, formats);
		        
		        // 6. read created files
		        System.out.println("\n6. reading created files:");
		        
		        System.out.println("\n--- content of example_simple.txt ---");
		        String simpleContent = readFile("example_simple.txt");
		        System.out.println(simpleContent);
		        
		        System.out.println("--- content of example_data.csv ---");
		        List<String[]> readData = readCSV("example_data.csv", ",");
		        for (String[] row : readData) {
		            System.out.println(String.join(" | ", row));
		        }
		        
		        System.out.println("\n--- content of example_lines.txt ---");
		        List<String> readLines = readLines("example_lines.txt");
		        for (int i = 0; i < readLines.size(); i++) {
		            System.out.println("line " + (i+1) + ": " + readLines.get(i));
		        }
		        
		        System.out.println("\n all files have been successfully created and read!");
		        System.out.println(" check the project directory to see the generated files.");
		        
		    } catch (IOException e) {
		        System.err.println(" error processing files: " + e.getMessage());
		        e.printStackTrace();
		    }
		}
	 private static void writeFile(String string, String string2) {
		// TODO Auto-generated method stub
		
	 }
	 
}
