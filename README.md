import java.util.ArrayList;
import java.util.List;

public class UtilityAppMain {

    // Base TariffPlan Class (abstract)
    abstract static class TariffPlan {
        protected double unitRate;
        
        public TariffPlan(double unitRate) {
            this.unitRate = unitRate;
        }

        public abstract double calculateCharge(int units);
    }

    // DomesticTariff Class (Inherits TariffPlan)
    static class DomesticTariff extends TariffPlan {
        public DomesticTariff(double unitRate) {
            super(unitRate);
        }

        @Override
        public double calculateCharge(int units) {
            return units * unitRate;
        }
    }

    // CommercialTariff Class (Inherits TariffPlan)
    static class CommercialTariff extends TariffPlan {
        public CommercialTariff(double unitRate) {
            super(unitRate);
        }

        @Override
        public double calculateCharge(int units) {
            return units * unitRate * 1.2; // Commercial Tariff has 20% higher charge.
        }
    }

    // Consumer Class
    static class Consumer {
        private int consumerId;
        private String name;
        private String address;
        private TariffPlan tariffPlan;
        private String status;

        public Consumer(int consumerId, String name, String address, TariffPlan tariffPlan, String status) {
            this.consumerId = consumerId;
            this.name = name;
            this.address = address;
            this.tariffPlan = tariffPlan;
            this.status = status;
        }

        // Getters and Setters
        public int getConsumerId() {
            return consumerId;
        }

        public String getName() {
            return name;
        }

        public TariffPlan getTariffPlan() {
            return tariffPlan;
        }

        public String getStatus() {
            return status;
        }
    }

    // Meter Class
    static class Meter {
        private int meterId;
        private Consumer consumer;
        private int lastReading;
        private String lastReadingDate;
        private boolean health;

        public Meter(int meterId, Consumer consumer, int lastReading, String lastReadingDate, boolean health) {
            this.meterId = meterId;
            this.consumer = consumer;
            this.lastReading = lastReading;
            this.lastReadingDate = lastReadingDate;
            this.health = health;
        }

        public void recordReading(int reading, String readingDate) {
            this.lastReading = reading;
            this.lastReadingDate = readingDate;
        }
    }

    // Bill Class
    static class Bill {
        private int billNo;
        private Consumer consumer;
        private int units;
        private double amount;
        private String dueDate;
        private String state;

        public Bill(int billNo, Consumer consumer, int units, String dueDate, String state) {
            this.billNo = billNo;
            this.consumer = consumer;
            this.units = units;
            this.dueDate = dueDate;
            this.state = state;
        }

        public void generateBill(boolean includePeakHours, int peakHoursUnits) {
            double charge = consumer.getTariffPlan().calculateCharge(units);
            if (includePeakHours) {
                charge += consumer.getTariffPlan().calculateCharge(peakHoursUnits); // Additional charge for peak hours
            }
            this.amount = charge;
        }

        public int getBillNo() {
            return billNo;
        }

        public double getAmount() {
            return amount;
        }

        public String getDueDate() {
            return dueDate;
        }

        public String getState() {
            return state;
        }

        public void setState(String state) {
            this.state = state;
        }
    }

    // UtilityService Class
    static class UtilityService {
        private List<Consumer> consumers = new ArrayList<>();
        private List<Bill> bills = new ArrayList<>();

        public void registerConsumer(Consumer consumer) {
            consumers.add(consumer);
        }

        public void recordReading(Meter meter, int reading, String readingDate) {
            meter.recordReading(reading, readingDate);
        }

        public void generateBill(int billNo, Consumer consumer, int units, String dueDate, String state) {
            Bill bill = new Bill(billNo, consumer, units, dueDate, state);
            bill.generateBill(false, 0); // Generate bill without peak hours
            bills.add(bill);
        }

        public void recordPayment(int billNo, double amountPaid) {
            for (Bill bill : bills) {
                if (bill.getBillNo() == billNo) {
                    bill.setState("Paid");
                    System.out.println("Payment of " + amountPaid + " recorded for Bill No: " + billNo);
                }
            }
        }

        public List<Bill> getBills() {
            return bills;
        }
    }

    public static void main(String[] args) {
        // Create Tariff Plans
        TariffPlan domesticTariff = new DomesticTariff(5.0);
        TariffPlan commercialTariff = new CommercialTariff(7.0);

        // Create Consumers
        Consumer consumer1 = new Consumer(1, "John Doe", "123 Elm Street", domesticTariff, "Active");
        Consumer consumer2 = new Consumer(2, "Jane Smith", "456 Oak Street", commercialTariff, "Active");

        // Create Meters
        Meter meter1 = new Meter(1, consumer1, 100, "2025-09-01", true);
        Meter meter2 = new Meter(2, consumer2, 200, "2025-09-01", true);

        // Create Utility Service
        UtilityService utilityService = new UtilityService();

        // Register consumers
        utilityService.registerConsumer(consumer1);
        utilityService.registerConsumer(consumer2);

        // Record readings
        utilityService.recordReading(meter1, 120, "2025-09-02");
        utilityService.recordReading(meter2, 220, "2025-09-02");

        // Generate bills
        utilityService.generateBill(1, consumer1, 120, "2025-09-30", "Unpaid");
        utilityService.generateBill(2, consumer2, 220, "2025-09-30", "Unpaid");

        // Record Payments
        utilityService.recordPayment(1, 600);
        utilityService.recordPayment(2, 1540);

        // Print all bills
        for (Bill bill : utilityService.getBills()) {
            System.out.println("Bill No: " + bill.getBillNo() + ", Amount: " + bill.getAmount() + ", Due Date: " + bill.getDueDate() + ", State: " + bill.getState());
        }
    }
}
