import java.util.Arrays;

/**
 * Class containing methods to validate and report scores.
 */
public class ScoreValidator {

    /**
     * Version 1: Takes two double scores as parameters.
     * Does not perform any test steps. If validation fails, prints "Invalid Score".
     * If valid, prints the letter grade and the final level helper message.
     * @param score1 First score
     * @param score2 Second score
     */
    public static void version1(double score1, double score2) {
        if (!isValid(score1) || !isValid(score2)) {
            System.out.println("Invalid Score");
            return;
        }
        
        char grade = getLetterGrade((score1 + score2) / 2);
        String level = getFinalLevelHelper((score1 + score2) / 2);
        System.out.println(grade);
        System.out.println(level);
    }

    /**
     * Version 2: Takes an array of double scores.
     * Each score must be validated. If any invalid, print "Invalid Score".
     * Otherwise, calculate average, get letter grade, print grade, then print final level helper.
     * @param scores Array of scores
     */
    public static void version2(double[] scores) {
        for (double score : scores) {
            if (!isValid(score)) {
                System.out.println("Invalid Score");
                return;
            }
        }
        
        double average = Arrays.stream(scores).average().orElse(0.0);
        char grade = getLetterGrade(average);
        String level = getFinalLevelHelper(average);
        System.out.println(grade);
        System.out.println(level);
    }

    /**
     * Helper: Check if score is valid (assumed 0-100).
     */
    private static boolean isValid(double score) {
        return score >= 0 && score <= 100;
    }

    /**
     * Helper: Get letter grade based on average.
     * Assumed standard: A >=90, B >=80, C >=70, D >=60, F <60.
     */
    private static char getLetterGrade(double avg) {
        if (avg >= 90) return 'A';
        if (avg >= 80) return 'B';
        if (avg >= 70) return 'C';
        if (avg >= 60) return 'D';
        return 'F';
    }

    /**
     * Helper: Get final level helper message based on high/low method manages.
     * Interpreted as high level if A/B, low if C/D/F.
     */
    private static String getFinalLevelHelper(double avg) {
        if (avg >= 80) {
            return "high level helper method manages";
        } else {
            return "lower level helper method manages";
        }
    }

    // Demo usage
    public static void main(String[] args) {
        version1(85.0, 92.0);  // Should print B\nhigh level helper method manages
        System.out.println();
        version2(new double[]{85.0, 92.0, 78.0});  // Average ~85, B, high
        System.out.println();
        version2(new double[]{85.0, -5.0});  // Invalid Score
    }
}
