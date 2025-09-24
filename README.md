import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.util.Arrays;
import javax.swing.*;
import javax.swing.border.LineBorder;

public class Calculate {
    int boardWidth = 360;
    int boardHeight = 540;

    // Color scheme
    Color customLightGray = new Color(212, 212, 210);
    Color customDarkGray = new Color(80, 80, 80);
    Color customBlack = new Color(28, 28, 28);
    Color customOrange = new Color(255, 149, 0);

    // Button labels (24 buttons: 6 rows × 4 columns)
    String[] buttonValues = {
        "AC", "+/-", "%", "√",
        "7", "8", "9", "/",
        "4", "5", "6", "*",
        "1", "2", "3", "-",
        "0", ".", "^", "+",
        "="// padding for 6x4 layout
    };

    String[] rightSymbols = { "/", "*", "-", "+", "=", "^" };
    String[] topSymbols = { "AC", "+/-", "%", "√" };

    JFrame frame = new JFrame("Calculator");
    JLabel displayLabel = new JLabel();
    JPanel displayPanel = new JPanel();
    JPanel buttonPanel = new JPanel();

    // Calculator state
    String A = "0";
    String operator = null;
    String B = null;

    public Calculate() {
        // Frame setup
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(boardWidth, boardHeight);
        frame.setLocationRelativeTo(null);
        frame.setResizable(false);
        frame.setLayout(new BorderLayout());

        // Display setup
        displayLabel.setBackground(customBlack);
        displayLabel.setForeground(Color.WHITE);
        displayLabel.setFont(new Font("Arial", Font.PLAIN, 40));
        displayLabel.setHorizontalAlignment(SwingConstants.RIGHT);
        displayLabel.setText("0");
        displayLabel.setOpaque(true);

        displayPanel.setLayout(new BorderLayout());
        displayPanel.add(displayLabel, BorderLayout.CENTER);
        frame.add(displayPanel, BorderLayout.NORTH);

        // Button grid
        buttonPanel.setLayout(new GridLayout(6, 4, 5, 5));
        buttonPanel.setBackground(customBlack);
        buttonPanel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));

        for (String value : buttonValues) {
            JButton button = new JButton(value);
            button.setFont(new Font("Arial", Font.PLAIN, 28));
            button.setFocusable(false);
            button.setBorder(new LineBorder(customBlack));

            // Style buttons
            if (value.equals("")) {
                button.setEnabled(false);
                button.setBackground(customBlack);
                button.setBorder(null);
            } else if (Arrays.asList(topSymbols).contains(value)) {
                button.setBackground(customLightGray);
                button.setForeground(customBlack);
            } else if (Arrays.asList(rightSymbols).contains(value)) {
                button.setBackground(customOrange);
                button.setForeground(Color.WHITE);
            } else {
                button.setBackground(customDarkGray);
                button.setForeground(Color.WHITE);
            }

            // Add to panel
            buttonPanel.add(button);

            // Handle button actions
            button.addActionListener(new ActionListener() {
                public void actionPerformed(ActionEvent e) {
                    String text = ((JButton) e.getSource()).getText();

                    if (Arrays.asList(rightSymbols).contains(text)) {
                        handleOperator(text);
                    } else if (Arrays.asList(topSymbols).contains(text)) {
                        handleTopSymbol(text);
                    } else {
                        handleInput(text);
                    }
                }
            });
        }

        frame.add(buttonPanel, BorderLayout.CENTER);
        frame.setVisible(true);
    }

    // Handle numbers and dot
    void handleInput(String value) {
        if (value.equals(".")) {
            if (!displayLabel.getText().contains(".")) {
                displayLabel.setText(displayLabel.getText() + ".");
            }
        } else {
            if (displayLabel.getText().equals("0")) {
                displayLabel.setText(value);
            } else {
                displayLabel.setText(displayLabel.getText() + value);
            }
        }
    }

    // Handle operators +, -, *, /, ^, =
    void handleOperator(String value) {
        if (value.equals("=") && operator != null) {
            B = displayLabel.getText();
            double result = calculate(Double.parseDouble(A), Double.parseDouble(B), operator);
            displayLabel.setText(removeZeroDecimal(result));
            A = Double.toString(result);
            operator = null;
            B = null;
        } else if (!value.equals("=")) {
            A = displayLabel.getText();
            operator = value;
            displayLabel.setText("0");
        }
    }

    // Handle AC, +/-, %, √
    void handleTopSymbol(String value) {
        double num = Double.parseDouble(displayLabel.getText());

        switch (value) {
            case "AC" -> {
                clearAll();
                displayLabel.setText("0");
            }
            case "+/-" -> {
                num *= -1;
                displayLabel.setText(removeZeroDecimal(num));
            }
            case "%" -> {
                num /= 100;
                displayLabel.setText(removeZeroDecimal(num));
            }
            case "√" -> {
                if (num < 0) {
                    displayLabel.setText("Error");
                } else {
                    double result = Math.sqrt(num);
                    displayLabel.setText(removeZeroDecimal(result));
                    A = removeZeroDecimal(result);
                    operator = null;
                    B = null;
                }
            }
        }
    }

    // Clear all state
    void clearAll() {
        A = "0";
        operator = null;
        B = null;
    }

    // Remove trailing .0
    String removeZeroDecimal(double num) {
        if (num % 1 == 0) {
            return Integer.toString((int) num);
        }
        return Double.toString(num);
    }

    // Perform calculations
    double calculate(double a, double b, String op) {
        return switch (op) {
            case "+" -> a + b;
            case "-" -> a - b;
            case "*" -> a * b;
            case "/" -> b != 0 ? a / b : 0;
            case "^" -> Math.pow(a, b);
            default -> 0;
        };
    }

    public static void main(String[] args) {
        new Calculate();
    }
}
