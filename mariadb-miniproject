package Weather;
import java.sql.*;
import java.util.Scanner;

public class Mysuru {
    public static void main(String[] args) {
        try
        {
            // Load MariaDB JDBC Driver
            Class.forName("org.mariadb.jdbc.Driver");
            System.out.println("Driver loaded successfully");

            // Database connection details
            String url = "jdbc:mariadb://localhost:3306/lib"; // Change `lib` to your database name
            String user = "root";  // Change this if your username is different
            String password = "bhargavi";  // Change this if your password is different

            // Establish connection
            Connection con = DriverManager.getConnection(url, user, password);
            System.out.println("Connection established successfully: " + con);
            Scanner sc = new Scanner(System.in);
            Statement stmt = con.createStatement();



            while(true) {
                System.out.println("1.Manage Books ");
                System.out.println("2.Manage Borrower ");
                System.out.println("3.Issue Books ");
                System.out.println("4.Return Books ");
                System.out.println("5.Exit Program ");
                System.out.println("Choose one option");
                int choice = sc.nextInt();
                if(choice==1){
                    System.out.println("1.Add Book");
                    System.out.println("2.View All Books");
                    System.out.println("3.Search Book");
                    System.out.println("4.Update Book ");
                    System.out.println("5.Exit Program ");
                    System.out.println("Enter your choice");
                    int option = sc.nextInt();
                    if(option==1){
                        sc.nextLine(); // Consume the leftover newline from previous input
                        System.out.println("Enter book title:");
                        String name = sc.nextLine();

                        System.out.println("Enter author name:");
                        String author = sc.nextLine();

                        System.out.println("Enter ISBN:");
                        int isbn = sc.nextInt();
                        sc.nextLine(); // Consume newline

                        System.out.println("Enter Genre:");
                        String Genre = sc.nextLine();

                        System.out.println("Enter number of copies:");
                        int copies = sc.nextInt();
                        sc.nextLine(); // Consume newline

                        System.out.println("Enter book status:");
                        String status = sc.nextLine();

                        String query = "INSERT INTO books (Title, Author, ISBN, Genre, Copies, Status) VALUES (?, ?, ?, ?, ?, ?)";
                        PreparedStatement p = con.prepareStatement(query);
                        p.setString(1, name);
                        p.setString(2, author);
                        p.setInt(3, isbn);
                        p.setString(4, Genre);
                        p.setInt(5, copies);
                        p.setString(6, status);

                        p.executeUpdate();
                        System.out.println("-----------------------------------");
                        System.out.println("Book inserted successfully!");
                        System.out.println("-----------------------------------");
                    }

                    else if(option==2){
                        ResultSet r = stmt.executeQuery("select * from books");
                        while (r.next())
                            System.out.println(r.getString(1) + "\t" +
                                    r.getString(2) + "\t" +
                                    r.getInt(3) + "\t" + r.getString(4) + "\t"
                                    + r.getInt(5) + "\t" + r.getString(6));
                    }
                    else if(option == 3) {
                        System.out.println("1. Search by title: ");
                        System.out.println("2. Search by author: ");
                        System.out.println("3. Search by ISBN: ");
                        System.out.println("4. Search by Genre: ");
                        int sch = sc.nextInt();
                        sc.nextLine(); // Consume the leftover newline

                        boolean found = false; // Flag to check if any book is found

                        if (sch == 1) {
                            System.out.println("Enter book title:");
                            String title = sc.nextLine();
                            String query = "SELECT * FROM books WHERE Title = ?";
                            PreparedStatement p = con.prepareStatement(query);
                            p.setString(1, title);
                            ResultSet r1 = p.executeQuery();

                            while (r1.next()) {
                                System.out.println(r1.getString(1) + "\t" +
                                        r1.getString(2) + "\t" +
                                        r1.getInt(3) + "\t" + r1.getString(4) + "\t"
                                        + r1.getInt(5) + "\t" + r1.getString(6));
                                found = true; // Set flag to true if a book is found
                            }

                            if (!found) {
                                System.out.println("The book with title '" + title + "' is not available.");
                            }
                        }
                        else if (sch == 2) {
                            System.out.println("Enter book author:");
                            String author = sc.nextLine();
                            String query = "SELECT * FROM books WHERE Author = ?";
                            PreparedStatement p = con.prepareStatement(query);
                            p.setString(1, author);
                            ResultSet r1 = p.executeQuery();

                            while (r1.next()) {
                                System.out.println(r1.getString(1) + "\t" +
                                        r1.getString(2) + "\t" +
                                        r1.getInt(3) + "\t" + r1.getString(4) + "\t"
                                        + r1.getInt(5) + "\t" + r1.getString(6));
                                found = true; // Set flag to true if a book is found
                            }

                            if (!found) {
                                System.out.println("No books by author '" + author + "' are available.");
                            }
                        }
                        else if (sch == 3) {
                            System.out.println("Enter book ISBN:");
                            int ISBN = sc.nextInt();
                            String query = "SELECT * FROM books WHERE ISBN = ?";
                            PreparedStatement p = con.prepareStatement(query);
                            p.setInt(1, ISBN);
                            ResultSet r1 = p.executeQuery();

                            while (r1.next()) {
                                System.out.println(r1.getString(1) + "\t" +
                                        r1.getString(2) + "\t" +
                                        r1.getInt(3) + "\t" + r1.getString(4) + "\t"
                                        + r1.getInt(5) + "\t" + r1.getString(6));
                                found = true; // Set flag to true if a book is found
                            }

                            if (!found) {
                                System.out.println("The book with ISBN '" + ISBN + "' is not available.");
                            }
                        }
                        else if (sch == 4) {
                            System.out.println("Enter book Genre:");
                            String Genre = sc.nextLine();
                            String query = "SELECT * FROM books WHERE Genre = ?";
                            PreparedStatement p = con.prepareStatement(query);
                            p.setString(1, Genre);
                            ResultSet r1 = p.executeQuery();

                            while (r1.next()) {
                                System.out.println(r1.getString(1) + "\t" +
                                        r1.getString(2) + "\t" +
                                        r1.getInt(3) + "\t" + r1.getString(4) + "\t"
                                        + r1.getInt(5) + "\t" + r1.getString(6));
                                found = true; // Set flag to true if a book is found
                            }

                            if (!found) {
                                System.out.println("No books in the genre '" + Genre + "' are available.");
                            }
                        }

                    }
                    else if (option == 4) {
                        System.out.println("Enter book ISBN to update: ");
                        int ISBN = sc.nextInt();
                        sc.nextLine(); // Consume the leftover newline

                        String query = "UPDATE books SET Status = 'Y' WHERE ISBN = ?";
                        try (PreparedStatement p = con.prepareStatement(query)) {
                            p.setInt(1, ISBN); // Bind the ISBN parameter as an integer

                            int rowsAffected = p.executeUpdate(); // Execute the update

                            if (rowsAffected > 0) {
                                System.out.println("Updated successfully!");
                            } else {
                                System.out.println("No book found with ISBN: " + ISBN);
                            }
                        } catch (SQLException e) {
                            System.out.println("An error occurred: " + e.getMessage());
                        }
                    }
                    else if (option == 5) {
                        System.exit(0);
                    }

                }



            }

        }
        catch(Exception e)
        {
            System.out.println(e);
        }
    }
}



