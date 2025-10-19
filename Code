import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class StudentRegistrationForm extends JFrame {

    // Components of the form
    private Container container;
    private JLabel titleLabel;
    private JLabel nameLabel;
    private JTextField nameText;
    private JLabel regLabel;
    private JTextField regText;
    private JLabel emailLabel;
    private JTextField emailText;
    private JLabel phoneLabel;
    private JTextField phoneText;
    private JButton registerButton;
    private JButton clearButton;

    public StudentRegistrationForm() {
        setTitle("Student Registration Form");
        setBounds(300, 90, 500, 400);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setResizable(false);

        container = getContentPane();
        container.setLayout(null);
        container.setBackground(new Color(240, 248, 255)); // Alice Blue

        // Title
        titleLabel = new JLabel("Registration Form");
        titleLabel.setFont(new Font("Arial", Font.BOLD, 24));
        titleLabel.setSize(300, 30);
        titleLabel.setLocation(150, 30);
        container.add(titleLabel);

        // Name field
        nameLabel = new JLabel("Name");
        nameLabel.setFont(new Font("Arial", Font.PLAIN, 16));
        nameLabel.setSize(100, 20);
        nameLabel.setLocation(50, 100);
        container.add(nameLabel);

        nameText = new JTextField();
        nameText.setFont(new Font("Arial", Font.PLAIN, 15));
        nameText.setSize(250, 25);
        nameText.setLocation(180, 100);
        container.add(nameText);

        // Registration number field
        regLabel = new JLabel("Reg. Number");
        regLabel.setFont(new Font("Arial", Font.PLAIN, 16));
        regLabel.setSize(100, 20);
        regLabel.setLocation(50, 140);
        container.add(regLabel);

        regText = new JTextField();
        regText.setFont(new Font("Arial", Font.PLAIN, 15));
        regText.setSize(250, 25);
        regText.setLocation(180, 140);
        container.add(regText);

        // Email field
        emailLabel = new JLabel("Email ID");
        emailLabel.setFont(new Font("Arial", Font.PLAIN, 16));
        emailLabel.setSize(100, 20);
        emailLabel.setLocation(50, 180);
        container.add(emailLabel);

        emailText = new JTextField();
        emailText.setFont(new Font("Arial", Font.PLAIN, 15));
        emailText.setSize(250, 25);
        emailText.setLocation(180, 180);
        container.add(emailText);

        // Phone number field
        phoneLabel = new JLabel("Phone No");
        phoneLabel.setFont(new Font("Arial", Font.PLAIN, 16));
        phoneLabel.setSize(100, 20);
        phoneLabel.setLocation(50, 220);
        container.add(phoneLabel);

        phoneText = new JTextField();
        phoneText.setFont(new Font("Arial", Font.PLAIN, 15));
        phoneText.setSize(250, 25);
        phoneText.setLocation(180, 220);
        container.add(phoneText);

        // Register button
        registerButton = new JButton("Register");
        registerButton.setFont(new Font("Arial", Font.BOLD, 15));
        registerButton.setSize(120, 30);
        registerButton.setLocation(120, 280);
        registerButton.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                if (validateInputs()) {
                    // --- JDBC Code Placeholder ---
                    // Here you would get the text from the fields:
                    // String name = nameText.getText();
                    // String regNo = regText.getText();
                    // ... and so on.
                    // Then, you would write the SQL INSERT statement to store these details in a database.
                    JOptionPane.showMessageDialog(container, "Registration Successful!");
                }
            }
        });
        container.add(registerButton);

        // Clear button
        clearButton = new JButton("Clear");
        clearButton.setFont(new Font("Arial", Font.BOLD, 15));
        clearButton.setSize(120, 30);
        clearButton.setLocation(260, 280);
        clearButton.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                clearFields();
            }
        });
        container.add(clearButton);
        
        setVisible(true);
    }
    
    // Method to validate user inputs
    private boolean validateInputs() {
        if (nameText.getText().isEmpty() || regText.getText().isEmpty() || emailText.getText().isEmpty() || phoneText.getText().isEmpty()) {
            JOptionPane.showMessageDialog(this, "Please fill in all fields.", "Validation Error", JOptionPane.ERROR_MESSAGE);
            return false;
        }
        // Additional more complex validation (e.g., email format) could be added here.
        return true;
    }

    // Method to clear all text fields
    private void clearFields() {
        nameText.setText("");
        regText.setText("");
        emailText.setText("");
        phoneText.setText("");
    }

    public static void main(String[] args) {
        // Run the form
        new StudentRegistrationForm();
    }
}
