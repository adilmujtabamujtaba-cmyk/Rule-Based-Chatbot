import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.util.ArrayList;
import java.util.List;

public class RuleBasedChatbotGUI {

    // Rule class with simple match types and an 'endConversation' flag
    static class Rule {
        enum Type { EXACT, CONTAINS, REGEX }

        final Type type;
        final String pattern;
        final String response;
        final boolean endConversation;

        Rule(Type type, String pattern, String response, boolean endConversation) {
            this.type = type;
            this.pattern = pattern;
            this.response = response;
            this.endConversation = endConversation;
        }

        boolean matches(String input) {
            if (input == null) return false;
            String normalized = input.trim();
            switch (type) {
                case EXACT:
                    return normalized.equalsIgnoreCase(pattern);
                case CONTAINS:
                    return normalized.toLowerCase().contains(pattern.toLowerCase());
                case REGEX:
                    try {
                        return normalized.matches(pattern);
                    } catch (Exception e) {
                        return false;
                    }
                default:
                    return false;
            }
        }
    }

    // EngineResponse bundles the text reply with whether it should end the conversation
    static class EngineResponse {
        final String text;
        final boolean end;

        EngineResponse(String text, boolean end) {
            this.text = text;
            this.end = end;
        }
    }

    // Simple RuleEngine
    static class RuleEngine {
        private final List<Rule> rules = new ArrayList<>();
        private String defaultResponse = "Sorry, I don't understand your question.";

        RuleEngine() {
            loadExampleRules();
        }

        void loadExampleRules() {
            // Following your example conversation:
            addRule(new Rule(Rule.Type.CONTAINS, "hello", "Hi! How can I help you?", false));
            addRule(new Rule(Rule.Type.CONTAINS, "hi", "Hi! How can I help you?", false));
            addRule(new Rule(Rule.Type.CONTAINS, "what is ai", "AI stands for Artificial Intelligence.", false));
            // A regex example: match "what is AI?" or "what is ai" with optional punctuation
            addRule(new Rule(Rule.Type.REGEX, "(?i).*what\\s+is\\s+ai\\b.*", "AI stands for Artificial Intelligence.", false));
            addRule(new Rule(Rule.Type.CONTAINS, "bye", "Goodbye! Have a nice day.", true));
            // You can add more rules here
        }

        void addRule(Rule r) {
            rules.add(r);
        }

        EngineResponse getResponse(String input) {
            if (input == null) return new EngineResponse(defaultResponse, false);
            // Check rules in insertion order
            for (Rule r : rules) {
                try {
                    if (r.matches(input)) {
                        return new EngineResponse(r.response, r.endConversation);
                    }
                } catch (Exception ignored) {}
            }
            return new EngineResponse(defaultResponse, false);
        }

        void setDefaultResponse(String d) { defaultResponse = d; }
    }

    // GUI components and wiring
    private final JFrame frame = new JFrame("Rule-based Chatbot");
    private final JTextArea conversation = new JTextArea();
    private final JTextField inputField = new JTextField();
    private final JButton sendBtn = new JButton("Send");
    private final JButton exitBtn = new JButton("Exit");

    private final RuleEngine engine = new RuleEngine();

    public RuleBasedChatbotGUI() {
        setupUI();
        appendBot("Hello! Ask me anything."); // initial greeting per your example
    }

    private void setupUI() {
        conversation.setEditable(false);
        conversation.setLineWrap(true);
        conversation.setWrapStyleWord(true);
        conversation.setFont(new Font(Font.MONOSPACED, Font.PLAIN, 13));

        JScrollPane scroll = new JScrollPane(conversation);
        JPanel bottom = new JPanel(new BorderLayout(6, 6));

        sendBtn.addActionListener(this::onSend);
        exitBtn.addActionListener(e -> frame.dispose());
        inputField.addActionListener(e -> sendBtn.doClick());

        JPanel rightButtons = new JPanel(new GridLayout(1, 2, 6, 6));
        rightButtons.add(sendBtn);
        rightButtons.add(exitBtn);

        bottom.add(inputField, BorderLayout.CENTER);
        bottom.add(rightButtons, BorderLayout.EAST);

        frame.setLayout(new BorderLayout(8, 8));
        frame.add(scroll, BorderLayout.CENTER);
        frame.add(bottom, BorderLayout.SOUTH);

        frame.setSize(600, 400);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLocationRelativeTo(null);
    }

    private void onSend(ActionEvent e) {
        if (!inputField.isEditable()) return;
        String userText = inputField.getText().trim();
        if (userText.isEmpty()) return;

        appendUser(userText);

        // Core algorithm: check rules -> show response or default
        EngineResponse resp = engine.getResponse(userText);
        appendBot(resp.text);

        inputField.setText("");

        // If the matched rule indicates conversation should end, disable input (follow flowchart End)
        if (resp.end) {
            appendBot("[Conversation ended]");
            inputField.setEditable(false);
            sendBtn.setEnabled(false);
        }
    }

    private void appendUser(String text) {
        conversation.append("User: " + text + "\n");
        conversation.setCaretPosition(conversation.getDocument().getLength());
    }

    private void appendBot(String text) {
        conversation.append("Chatbot: " + text + "\n");
        conversation.setCaretPosition(conversation.getDocument().getLength());
    }

    public void show() {
        SwingUtilities.invokeLater(() -> frame.setVisible(true));
    }

    public static void main(String[] args) {
        RuleBasedChatbotGUI app = new RuleBasedChatbotGUI();
        app.show();
    }
}
