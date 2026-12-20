lhm/ocl/Ocl.java
  1  package lhm.ocl;
  2  
  3  /**
  4   * Tiny "design by contract" helper. Each OCL constraint written in the model is translated to one
  5   * call of pre(), post() or inv(). The constraint id links the Java check to the OCL text and to the tests.
  6   */
  7  public final class Ocl {
  8      private static volatile boolean enabled = true;
  9  
 10      private Ocl() { }
 11  
 12      /** Checks can be switched off in production (they are always on in the tests). */
 13      public static void setEnabled(boolean value) { enabled = value; }
 14      public static boolean isEnabled() { return enabled; }
 15  
 16      public static void pre(String id, boolean condition, String message) {
 17          check(OclViolation.Kind.PRECONDITION, id, condition, message);
 18      }
 19  
 20      public static void post(String id, boolean condition, String message) {
 21          check(OclViolation.Kind.POSTCONDITION, id, condition, message);
 22      }
 23  
 24      public static void inv(String id, boolean condition, String message) {
 25          check(OclViolation.Kind.INVARIANT, id, condition, message);
 26      }
 27  
 28      private static void check(OclViolation.Kind kind, String id, boolean condition, String message) {
 29          if (enabled && !condition) {
 30              throw new OclViolation(kind, id, message);
 31          }
 32      }
 33  }

lhm/ocl/OclViolation.java
  1  package lhm.ocl;
  2  
  3  /** Thrown when an OCL pre-condition, post-condition or invariant is not satisfied. */
  4  public class OclViolation extends RuntimeException {
  5      public enum Kind { PRECONDITION, POSTCONDITION, INVARIANT }
  6  
  7      private final Kind kind;
  8      private final String constraintId;
  9  
 10      public OclViolation(Kind kind, String constraintId, String message) {
 11          super(kind + " " + constraintId + " violated: " + message);
 12          this.kind = kind;
 13          this.constraintId = constraintId;
 14      }
 15  
 16      public Kind getKind() { return kind; }
 17      public String getConstraintId() { return constraintId; }
 18  }

lhm/model/Appointment.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.time.LocalDateTime;
  6  import java.util.Objects;
  7  
  8  /** A walk-in or on-line appointment request made by a client. */
  9  public class Appointment {
 10      private final String appointmentId;
 11      private final Client client;
 12      private final LocalDateTime dateTime;
 13      private final Mode mode;
 14      private boolean confirmed;
 15  
 16      public Appointment(String appointmentId, Client client, LocalDateTime dateTime, Mode mode) {
 17          this.appointmentId = Objects.requireNonNull(appointmentId);
 18          this.client = Objects.requireNonNull(client);
 19          this.dateTime = Objects.requireNonNull(dateTime);
 20          this.mode = Objects.requireNonNull(mode);
 21      }
 22  
 23      public String getAppointmentId() { return appointmentId; }
 24      public Client getClient() { return client; }
 25      public LocalDateTime getDateTime() { return dateTime; }
 26      public Mode getMode() { return mode; }
 27      public boolean isConfirmed() { return confirmed; }
 28  
 29      public void confirm() {
 30          // OCL: context Appointment::confirm() pre A_CONF_PRE1: not self.confirmed
 31          Ocl.pre("A_CONF_PRE1", !confirmed, "appointment " + appointmentId + " is already confirmed");
 32          confirmed = true;
 33          // OCL: context Appointment::confirm() post A_CONF_POST1: self.confirmed
 34          Ocl.post("A_CONF_POST1", confirmed, "appointment must be confirmed");
 35      }
 36  }

lhm/model/Client.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.util.*;
  6  
  7  /** A patient of LHM. Owns exactly one MedicalRecord (composition) and 0..* treatment courses. */
  8  public class Client {
  9      private final String clientId;
 10      private final String fullName;
 11      private final String contact;
 12      private final MedicalRecord medicalRecord;
 13      private InsurancePolicy insurancePolicy;                       // 0..1
 14      private final List<TreatmentCourse> courses = new ArrayList<>(); // 0..*
 15      private final List<Appointment> appointments = new ArrayList<>(); // 0..*
 16  
 17      public Client(String clientId, String fullName, String contact) {
 18          // OCL: context Client inv CL_INV1: self.fullName.size() > 0
 19          Ocl.inv("CL_INV1", fullName != null && !fullName.isBlank(), "client name must not be blank");
 20          this.clientId = Objects.requireNonNull(clientId);
 21          this.fullName = fullName;
 22          this.contact = Objects.requireNonNull(contact);
 23          this.medicalRecord = new MedicalRecord(clientId);
 24      }
 25  
 26      public String getClientId() { return clientId; }
 27      public String getFullName() { return fullName; }
 28      public String getContact() { return contact; }
 29      public MedicalRecord getMedicalRecord() { return medicalRecord; }
 30  
 31      public InsurancePolicy getInsurancePolicy() { return insurancePolicy; }
 32      public void setInsurancePolicy(InsurancePolicy policy) { this.insurancePolicy = policy; }
 33  
 34      public List<TreatmentCourse> getCourses() { return Collections.unmodifiableList(courses); }
 35      public List<Appointment> getAppointments() { return Collections.unmodifiableList(appointments); }
 36  
 37      void addCourse(TreatmentCourse course) { courses.add(course); }
 38      public void addAppointment(Appointment appointment) { appointments.add(appointment); }
 39  
 40      public ClientInfo getDetails() { return new ClientInfo(clientId, fullName, contact); }
 41  }

lhm/model/ClientInfo.java
  1  package lhm.model;
  2  
  3  /** Read-only view of a client's contact details (returned by Client.getDetails()). */
  4  public record ClientInfo(String clientId, String fullName, String contact) { }

lhm/model/ClinicalReport.java
  1  package lhm.model;
  2  
  3  import java.math.BigDecimal;
  4  import java.util.*;
  5  
  6  /** Clinical report with attached documents (documents are stored by name only in this prototype). */
  7  public class ClinicalReport extends TreatmentItem {
  8      private final List<String> attachedDocuments = new ArrayList<>();
  9  
 10      public ClinicalReport(String description, BigDecimal baseCost) { super(description, baseCost); }
 11  
 12      public void attach(String documentName) { attachedDocuments.add(documentName); }
 13      public List<String> getAttachedDocuments() { return Collections.unmodifiableList(attachedDocuments); }
 14  
 15      @Override
 16      protected BigDecimal serviceCost() { return baseCost; }
 17  }

lhm/model/Consultant.java
  1  package lhm.model;
  2  
  3  public class Consultant extends Practitioner {
  4      public Consultant(String practitionerId, String name, String contact) { super(practitionerId, name, contact); }
  5  
  6      public String advise() { return "Consultant " + getName() + " gives advice"; }
  7  
  8      @Override
  9      public String role() { return "Consultant"; }
 10  }

lhm/model/Consultation.java
  1  package lhm.model;
  2  
  3  import java.math.BigDecimal;
  4  
  5  /** Consultation or check-up, charged per hour (baseCost = hourly rate). */
  6  public class Consultation extends TreatmentItem {
  7      private final int hours;
  8  
  9      public Consultation(String description, BigDecimal hourlyRate, int hours) {
 10          super(description, hourlyRate);
 11          this.hours = hours;
 12      }
 13  
 14      @Override
 15      protected BigDecimal serviceCost() { return baseCost.multiply(BigDecimal.valueOf(hours)); }
 16  }

lhm/model/CostBreakdown.java
  1  package lhm.model;
  2  
  3  import java.math.BigDecimal;
  4  
  5  /** Immutable result of a cost estimate: how the total is made up and who pays what. */
  6  public record CostBreakdown(BigDecimal itemsTotal, BigDecimal surcharge, BigDecimal total,
  7                              BigDecimal insurerShare, BigDecimal clientShare) { }

lhm/model/CourseStatus.java
  1  package lhm.model;
  2  
  3  /** Life-cycle states of a treatment course. */
  4  public enum CourseStatus { PLANNED, ACTIVE, COMPLETED, CANCELLED }

lhm/model/InsurancePolicy.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.math.BigDecimal;
  6  import java.time.LocalDate;
  7  import java.util.*;
  8  
  9  /**
 10   * Insurance policy provided by an insurer. It covers a percentage of the bill and may add surcharges
 11   * that depend on the type of treatment item (case study: "additional surcharges and costing").
 12   */
 13  public class InsurancePolicy {
 14      private final String policyNo;
 15      private final String insurerName;
 16      private final BigDecimal coverPercentage;
 17      private final LocalDate validUntil;
 18      private final Map<Class<? extends TreatmentItem>, BigDecimal> surchargeRules = new LinkedHashMap<>();
 19  
 20      public InsurancePolicy(String policyNo, String insurerName, BigDecimal coverPercentage, LocalDate validUntil) {
 21          // OCL: context InsurancePolicy inv P_INV1: self.coverPercentage >= 0 and self.coverPercentage <= 100
 22          Ocl.inv("P_INV1", coverPercentage.signum() >= 0 && coverPercentage.compareTo(new BigDecimal("100")) <= 0,
 23                  "cover percentage must be between 0 and 100");
 24          this.policyNo = policyNo;
 25          this.insurerName = insurerName;
 26          this.coverPercentage = coverPercentage;
 27          this.validUntil = validUntil;
 28      }
 29  
 30      public String getPolicyNo() { return policyNo; }
 31      public String getInsurerName() { return insurerName; }
 32  
 33      /** Adds a surcharge of ratePercent % for every item of the given type (first matching rule wins). */
 34      public InsurancePolicy addSurchargeRule(Class<? extends TreatmentItem> type, String ratePercent) {
 35          surchargeRules.put(type, new BigDecimal(ratePercent));
 36          return this;
 37      }
 38  
 39      public boolean isValidOn(LocalDate date) { return !date.isAfter(validUntil); }
 40  
 41      public BigDecimal calculateSurcharge(Collection<? extends TreatmentItem> items) {
 42          BigDecimal total = Money.ZERO;
 43          for (TreatmentItem item : items) {
 44              for (Map.Entry<Class<? extends TreatmentItem>, BigDecimal> rule : surchargeRules.entrySet()) {
 45                  if (rule.getKey().isInstance(item)) {
 46                      total = total.add(item.calculateCost().multiply(rule.getValue()).divide(new BigDecimal("100")));
 47                      break;
 48                  }
 49              }
 50          }
 51          return Money.round(total);
 52      }
 53  
 54      /** Insurer's share of a bill that already includes the surcharges. */
 55      public BigDecimal calculateCover(BigDecimal billTotal) {
 56          return Money.round(billTotal.multiply(coverPercentage).divide(new BigDecimal("100")));
 57      }
 58  
 59      /** Insurer's share for a whole course (items + surcharges), as used in the sequence diagram. */
 60      public BigDecimal calculateCover(TreatmentCourse course) {
 61          BigDecimal items = Money.ZERO;
 62          for (TreatmentItem i : course.getItems()) items = items.add(i.calculateCost());
 63          return calculateCover(items.add(calculateSurcharge(course.getItems())));
 64      }
 65  }

lhm/model/Invoice.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.math.BigDecimal;
  6  
  7  /** Invoice for a treatment course (amount + surcharge), split between insurer and client. */
  8  public class Invoice {
  9      private final String invoiceId;
 10      private final BigDecimal amount;
 11      private final BigDecimal surcharge;
 12      private final BigDecimal insurerShare;
 13      private InvoiceStatus status = InvoiceStatus.ISSUED;
 14  
 15      public Invoice(String invoiceId, BigDecimal amount, BigDecimal surcharge, BigDecimal insurerShare) {
 16          // OCL: context Invoice inv V_INV1: self.amount >= 0 and self.surcharge >= 0
 17          Ocl.inv("V_INV1", amount.signum() >= 0 && surcharge.signum() >= 0, "amount and surcharge must be >= 0");
 18          this.invoiceId = invoiceId;
 19          this.amount = Money.round(amount);
 20          this.surcharge = Money.round(surcharge);
 21          this.insurerShare = Money.round(insurerShare);
 22          // OCL: context Invoice inv V_INV2: self.insurerShare >= 0 and self.insurerShare <= self.calculateTotal()
 23          Ocl.inv("V_INV2", this.insurerShare.signum() >= 0 && this.insurerShare.compareTo(calculateTotal()) <= 0,
 24                  "insurer share must be between 0 and the invoice total");
 25      }
 26  
 27      public String getInvoiceId() { return invoiceId; }
 28      public BigDecimal getAmount() { return amount; }
 29      public BigDecimal getSurcharge() { return surcharge; }
 30      public BigDecimal getInsurerShare() { return insurerShare; }
 31      public InvoiceStatus getStatus() { return status; }
 32  
 33      public BigDecimal calculateTotal() { return amount.add(surcharge); }
 34  
 35      public BigDecimal getClientShare() { return calculateTotal().subtract(insurerShare); }
 36  
 37      public void markPaid() { status = InvoiceStatus.PAID; }
 38  
 39      public void voidInvoice() { if (status == InvoiceStatus.ISSUED) status = InvoiceStatus.VOID; }
 40  }

lhm/model/InvoiceStatus.java
  1  package lhm.model;
  2  
  3  public enum InvoiceStatus { ISSUED, PAID, VOID }

lhm/model/MedicalEntry.java
  1  package lhm.model;
  2  
  3  import java.time.LocalDate;
  4  
  5  /** One line of a client's medical history, e.g. category "Vaccination" on 2024-03-12. */
  6  public record MedicalEntry(String category, LocalDate date, String description) { }

lhm/model/MedicalRecord.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.time.LocalDate;
  6  import java.util.*;
  7  
  8  /** The full medical history of ONE client (composition: it cannot exist without the client). */
  9  public class MedicalRecord {
 10      private final String clientId;
 11      private final Set<String> allergies = new LinkedHashSet<>();
 12      private final List<MedicalEntry> entries = new ArrayList<>();
 13  
 14      public MedicalRecord(String clientId) { this.clientId = Objects.requireNonNull(clientId); }
 15  
 16      public String getClientId() { return clientId; }
 17  
 18      public void addEntry(MedicalEntry entry) { entries.add(Objects.requireNonNull(entry)); }
 19  
 20      public void addAllergy(String substance) { allergies.add(normalise(substance)); }
 21  
 22      public Set<String> getAllergies() { return Collections.unmodifiableSet(allergies); }
 23  
 24      public boolean isAllergicTo(String substance) { return allergies.contains(normalise(substance)); }
 25  
 26      /** History of one category (null = all categories) between two dates, oldest first. */
 27      public List<MedicalEntry> getHistory(String category, LocalDate from, LocalDate to) {
 28          // OCL: context MedicalRecord::getHistory(category : String, from : Date, to : Date) : Sequence(MedicalEntry)
        | pre MR_HIST_PRE1: from <= to
 29          Ocl.pre("MR_HIST_PRE1", !from.isAfter(to), "'from' must not be after 'to'");
 30          List<MedicalEntry> result = entries.stream()
 31                  .filter(e -> category == null || e.category().equalsIgnoreCase(category))
 32                  .filter(e -> !e.date().isBefore(from) && !e.date().isAfter(to))
 33                  .sorted(Comparator.comparing(MedicalEntry::date))
 34                  .toList();
 35          // OCL: context MedicalRecord::getHistory(category : String, from : Date, to : Date) : Sequence(MedicalEntry)
        | post MR_HIST_POST1: result->forAll(e | e.date >= from and e.date <= to)
 36          Ocl.post("MR_HIST_POST1", result.stream().allMatch(e -> !e.date().isBefore(from) && !e.date().isAfter(to)),
 37                  "every returned entry must lie inside the interval");
 38          return result;
 39      }
 40  
 41      /** Entries grouped by treatment category (used for the printed history). */
 42      public Map<String, List<MedicalEntry>> groupedByCategory(LocalDate from, LocalDate to) {
 43          Map<String, List<MedicalEntry>> grouped = new TreeMap<>();
 44          for (MedicalEntry e : getHistory(null, from, to)) {
 45              grouped.computeIfAbsent(e.category(), k -> new ArrayList<>()).add(e);
 46          }
 47          return grouped;
 48      }
 49  
 50      private static String normalise(String s) { return s.trim().toLowerCase(Locale.ROOT); }
 51  }

lhm/model/Medicine.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.math.BigDecimal;
  6  
  7  /** Medicine or tablets (baseCost = price of one unit). */
  8  public class Medicine extends TreatmentItem {
  9      private final int quantity;
 10      private final String activeSubstance;
 11  
 12      public Medicine(String description, BigDecimal unitPrice, int quantity, String activeSubstance) {
 13          super(description, unitPrice);
 14          // OCL: context Medicine inv M_INV1: self.quantity >= 1
 15          Ocl.inv("M_INV1", quantity >= 1, "quantity must be at least 1");
 16          this.quantity = quantity;
 17          this.activeSubstance = activeSubstance;
 18      }
 19  
 20      public String getActiveSubstance() { return activeSubstance; }
 21  
 22      @Override
 23      protected BigDecimal serviceCost() { return baseCost.multiply(BigDecimal.valueOf(quantity)); }
 24  }

lhm/model/Mode.java
  1  package lhm.model;
  2  
  3  /** How an appointment was requested. */
  4  public enum Mode { WALK_IN, ONLINE }

lhm/model/Money.java
  1  package lhm.model;
  2  
  3  import java.math.BigDecimal;
  4  import java.math.RoundingMode;
  5  
  6  /** Money helper: BigDecimal with 2 decimals, so no floating point rounding errors in invoices. */
  7  public final class Money {
  8      public static final BigDecimal ZERO = new BigDecimal("0.00");
  9  
 10      private Money() { }
 11  
 12      public static BigDecimal of(String value) { return round(new BigDecimal(value)); }
 13  
 14      public static BigDecimal round(BigDecimal value) { return value.setScale(2, RoundingMode.HALF_UP); }
 15  
 16      public static boolean equal(BigDecimal a, BigDecimal b) { return a.compareTo(b) == 0; }
 17  }

lhm/model/Operation.java
  1  package lhm.model;
  2  
  3  import java.math.BigDecimal;
  4  
  5  public class Operation extends TreatmentItem {
  6      private final BigDecimal theatreFee;
  7  
  8      public Operation(String description, BigDecimal baseCost, BigDecimal theatreFee) {
  9          super(description, baseCost);
 10          this.theatreFee = Money.round(theatreFee);
 11      }
 12  
 13      @Override
 14      protected BigDecimal serviceCost() { return baseCost.add(theatreFee); }
 15  }

lhm/model/Practitioner.java
  1  package lhm.model;
  2  
  3  import java.time.LocalDate;
  4  import java.util.*;
  5  
  6  /** Abstract practitioner: Surgeon and Consultant share identity, contact details and availability. */
  7  public abstract class Practitioner {
  8      private final String practitionerId;
  9      private final String name;
 10      private final String contact;
 11      private final Set<LocalDate> unavailable = new HashSet<>();
 12  
 13      protected Practitioner(String practitionerId, String name, String contact) {
 14          this.practitionerId = Objects.requireNonNull(practitionerId);
 15          this.name = Objects.requireNonNull(name);
 16          this.contact = Objects.requireNonNull(contact);
 17      }
 18  
 19      public String getPractitionerId() { return practitionerId; }
 20      public String getName() { return name; }
 21      public String getContact() { return contact; }
 22  
 23      public boolean isAvailable(LocalDate date) { return !unavailable.contains(date); }
 24      public void markUnavailable(LocalDate date) { unavailable.add(date); }
 25  
 26      /** Role name, implemented by each subclass (polymorphism). */
 27      public abstract String role();
 28  }

lhm/model/Prescription.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.math.BigDecimal;
  6  
  7  /** A prescription. A practitioner can suspend or cancel it at any time. */
  8  public class Prescription extends TreatmentItem {
  9      private final String prescriptionId;
 10      private final String activeSubstance;
 11      private PrescriptionStatus status = PrescriptionStatus.ACTIVE;
 12  
 13      public Prescription(String prescriptionId, String description, String activeSubstance, BigDecimal dispensingFee) {
 14          super(description, dispensingFee);
 15          this.prescriptionId = prescriptionId;
 16          this.activeSubstance = activeSubstance;
 17      }
 18  
 19      public String getPrescriptionId() { return prescriptionId; }
 20      public String getActiveSubstance() { return activeSubstance; }
 21      public PrescriptionStatus getStatus() { return status; }
 22  
 23      /** Only an ACTIVE prescription can be collected at a surgery. */
 24      public boolean isCollectable() { return status == PrescriptionStatus.ACTIVE; }
 25  
 26      public void suspend() {
 27          // OCL: context Prescription::suspend() pre RX_SUS_PRE1: self.status = PrescriptionStatus::ACTIVE
 28          Ocl.pre("RX_SUS_PRE1", status == PrescriptionStatus.ACTIVE, "only an ACTIVE prescription can be suspended");
 29          status = PrescriptionStatus.SUSPENDED;
 30          // OCL: context Prescription::suspend() post RX_SUS_POST1: self.status = PrescriptionStatus::SUSPENDED
 31          Ocl.post("RX_SUS_POST1", status == PrescriptionStatus.SUSPENDED, "status must be SUSPENDED");
 32      }
 33  
 34      public void cancel() {
 35          // OCL: context Prescription::cancel() pre RX_CAN_PRE1: self.status <> PrescriptionStatus::CANCELLED
 36          Ocl.pre("RX_CAN_PRE1", status != PrescriptionStatus.CANCELLED, "prescription is already cancelled");
 37          status = PrescriptionStatus.CANCELLED;
 38          // OCL: context Prescription::cancel() post RX_CAN_POST1: self.status = PrescriptionStatus::CANCELLED
 39          Ocl.post("RX_CAN_POST1", status == PrescriptionStatus.CANCELLED, "status must be CANCELLED");
 40      }
 41  
 42      @Override
 43      protected BigDecimal serviceCost() { return baseCost; }
 44  }

lhm/model/PrescriptionStatus.java
  1  package lhm.model;
  2  
  3  public enum PrescriptionStatus { ACTIVE, SUSPENDED, CANCELLED }

lhm/model/RepeatPrescription.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.math.BigDecimal;
  6  import java.time.LocalDate;
  7  
  8  /** A prescription that the system can repeat automatically every intervalDays days. */
  9  public class RepeatPrescription extends Prescription {
 10      private final LocalDate nextDue;
 11      private final int intervalDays;
 12      private final String baseId;
 13      private final int generation;
 14  
 15      public RepeatPrescription(String prescriptionId, String description, String activeSubstance,
 16                                BigDecimal dispensingFee, LocalDate nextDue, int intervalDays) {
 17          this(prescriptionId, prescriptionId, 0, description, activeSubstance, dispensingFee, nextDue, intervalDays);
 18      }
 19  
 20      private RepeatPrescription(String id, String baseId, int generation, String description, String activeSubstance,
 21                                 BigDecimal dispensingFee, LocalDate nextDue, int intervalDays) {
 22          super(id, description, activeSubstance, dispensingFee);
 23          this.baseId = baseId;
 24          this.generation = generation;
 25          this.nextDue = nextDue;
 26          this.intervalDays = intervalDays;
 27      }
 28  
 29      public LocalDate getNextDue() { return nextDue; }
 30  
 31      /** Produces the next prescription in the series (id "RX-1/1", "RX-1/2", ...). */
 32      public RepeatPrescription generateNext() {
 33          // OCL: context RepeatPrescription::generateNext() : RepeatPrescription pre RX_GEN_PRE1: self.status =
        | PrescriptionStatus::ACTIVE
 34          Ocl.pre("RX_GEN_PRE1", getStatus() == PrescriptionStatus.ACTIVE, "only an ACTIVE prescription can be
        | repeated");
 35          RepeatPrescription next = new RepeatPrescription(baseId + "/" + (generation + 1), baseId, generation + 1,
 36                  getDescription(), getActiveSubstance(), getBaseCost(), nextDue.plusDays(intervalDays), intervalDays);
 37          // OCL: context RepeatPrescription::generateNext() : RepeatPrescription post RX_GEN_POST1: result.nextDue >
        | self.nextDue
 38          Ocl.post("RX_GEN_POST1", next.nextDue.isAfter(nextDue), "next due date must be later");
 39          return next;
 40      }
 41  }

lhm/model/Surgeon.java
  1  package lhm.model;
  2  
  3  public class Surgeon extends Practitioner {
  4      public Surgeon(String practitionerId, String name, String contact) { super(practitionerId, name, contact); }
  5  
  6      public String performOperation(Operation operation) {
  7          return "Surgeon " + getName() + " performs: " + operation.getDescription();
  8      }
  9  
 10      @Override
 11      public String role() { return "Surgeon"; }
 12  }

lhm/model/TreatmentCourse.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.math.BigDecimal;
  6  import java.time.LocalDate;
  7  import java.util.*;
  8  
  9  /**
 10   * A treatment course: the central entity of the use case "Manage Treatment Course".
 11   * Life-cycle: PLANNED -> ACTIVE -> COMPLETED, or PLANNED/ACTIVE -> CANCELLED -> ACTIVE (restart).
 12   * Every public operation checks its OCL pre-conditions, changes state, re-checks the invariants and then
 13   * checks its post-conditions.
 14   */
 15  public class TreatmentCourse {
 16      /** Additional fee charged when an existing treatment is re-started (case study). */
 17      public static final BigDecimal RESTART_FEE = Money.of("75.00");
 18  
 19      private final String courseId;
 20      private final Client client;
 21      private final LocalDate startDate;
 22      private LocalDate plannedEndDate;
 23      private CourseStatus status = CourseStatus.PLANNED;
 24      private final List<TreatmentItem> items = new ArrayList<>();            // 1..* once an estimate exists
 25      private final List<Practitioner> practitioners = new ArrayList<>();     // 1..* once the course runs
 26      private final List<Invoice> invoices = new ArrayList<>();               // 1..* once the estimate is agreed
 27      private BigDecimal estimatedCost;
 28      private BigDecimal finalCost;
 29      private LocalDate completionDate;
 30      private boolean estimateAgreed;
 31      private int restartCount;
 32      private CostBreakdown breakdown;
 33  
 34      public TreatmentCourse(String courseId, Client client, LocalDate startDate, LocalDate plannedEndDate) {
 35          this.courseId = Objects.requireNonNull(courseId);
 36          this.client = Objects.requireNonNull(client);
 37          this.startDate = Objects.requireNonNull(startDate);
 38          this.plannedEndDate = Objects.requireNonNull(plannedEndDate);
 39          verifyInvariants();
 40          client.addCourse(this);
 41      }
 42  
 43      // ---------------------------------------------------------------- queries
 44      public String getCourseId() { return courseId; }
 45      public Client getClient() { return client; }
 46      public LocalDate getStartDate() { return startDate; }
 47      public LocalDate getPlannedEndDate() { return plannedEndDate; }
 48      public CourseStatus getStatus() { return status; }
 49      public List<TreatmentItem> getItems() { return Collections.unmodifiableList(items); }
 50      public List<Practitioner> getPractitioners() { return Collections.unmodifiableList(practitioners); }
 51      public List<Invoice> getInvoices() { return Collections.unmodifiableList(invoices); }
 52      public BigDecimal getEstimatedCost() { return estimatedCost; }
 53      public BigDecimal getFinalCost() { return finalCost; }
 54      public LocalDate getCompletionDate() { return completionDate; }
 55      public boolean isEstimateAgreed() { return estimateAgreed; }
 56      public int getRestartCount() { return restartCount; }
 57      public CostBreakdown getBreakdown() { return breakdown; }
 58  
 59      /** The contact practitioner is the first one allocated (responsible for the estimate). */
 60      public Practitioner getContactPractitioner() { return practitioners.isEmpty() ? null : practitioners.get(0); }
 61  
 62      public List<Prescription> getPrescriptions() {
 63          List<Prescription> result = new ArrayList<>();
 64          for (TreatmentItem i : items) if (i instanceof Prescription p) result.add(p);
 65          return result;
 66      }
 67  
 68      private boolean isOpen() { return status == CourseStatus.PLANNED || status == CourseStatus.ACTIVE; }
 69  
 70      // ------------------------------------------------------------- invariants
 71      /** Checks all class invariants (public so that the tests can use fault injection). */
 72      public void verifyInvariants() {
 73          // OCL: context TreatmentCourse inv C_INV1: self.plannedEndDate > self.startDate
 74          Ocl.inv("C_INV1", plannedEndDate.isAfter(startDate), "planned end date must be after the start date");
 75          boolean running = status == CourseStatus.ACTIVE || status == CourseStatus.COMPLETED;
 76          // OCL: context TreatmentCourse inv C_INV2: (self.status = CourseStatus::ACTIVE or self.status =
        | CourseStatus::COMPLETED) implies self.practitioners->notEmpty()
 77          Ocl.inv("C_INV2", !running || !practitioners.isEmpty(), "a running course needs at least one practitioner");
 78          // OCL: context TreatmentCourse inv C_INV3: self.estimateAgreed implies self.invoices->notEmpty()
 79          Ocl.inv("C_INV3", !estimateAgreed || !invoices.isEmpty(), "an agreed estimate must have an invoice");
 80          // OCL: context TreatmentCourse inv C_INV4: (self.status = CourseStatus::COMPLETED) implies (self.finalCost >=
        | 0 and self.completionDate >= self.startDate)
 81          Ocl.inv("C_INV4", status != CourseStatus.COMPLETED || (finalCost != null && finalCost.signum() >= 0
 82                  && completionDate != null && !completionDate.isBefore(startDate)), "completed course needs final cost
        | and date");
 83          // OCL: context TreatmentCourse inv C_INV5: (self.status = CourseStatus::ACTIVE or self.status =
        | CourseStatus::COMPLETED) and self.items->exists(i | i.oclIsKindOf(Operation)) implies self.practitioners->exists(p |
        | p.oclIsKindOf(Surgeon))
 84          Ocl.inv("C_INV5", !(running && hasOperation()) || hasSurgeon(), "an operation needs a surgeon on the course");
 85          // OCL: context TreatmentCourse inv C_INV6: self.practitioners->isUnique(p | p.practitionerId)
 86          Ocl.inv("C_INV6", practitioners.stream().map(Practitioner::getPractitionerId).distinct().count() ==
        | practitioners.size(),
 87                  "a practitioner can only be allocated once");
 88      }
 89  
 90      private boolean hasOperation() { return items.stream().anyMatch(i -> i instanceof Operation); }
 91      private boolean hasSurgeon() { return practitioners.stream().anyMatch(p -> p instanceof Surgeon); }
 92  
 93      // -------------------------------------------------------------- operations
 94      public void allocatePractitioner(Practitioner practitioner) {
 95          // OCL: context TreatmentCourse::allocatePractitioner(p : Practitioner) pre C_ALLOC_PRE1: self.status =
        | CourseStatus::PLANNED or self.status = CourseStatus::ACTIVE
 96          Ocl.pre("C_ALLOC_PRE1", isOpen(), "practitioners can only be allocated to an open course");
 97          // OCL: context TreatmentCourse::allocatePractitioner(p : Practitioner) pre C_ALLOC_PRE2:
        | p.isAvailable(self.startDate)
 98          Ocl.pre("C_ALLOC_PRE2", practitioner.isAvailable(startDate), practitioner.getName() + " is not available on " +
        | startDate);
 99          // OCL: context TreatmentCourse::allocatePractitioner(p : Practitioner) pre C_ALLOC_PRE3: not
        | self.practitioners->includes(p)
100          Ocl.pre("C_ALLOC_PRE3", !practitioners.contains(practitioner), "practitioner is already allocated");
101          int before = practitioners.size();
102          practitioners.add(practitioner);
103          verifyInvariants();
104          // OCL: context TreatmentCourse::allocatePractitioner(p : Practitioner) post C_ALLOC_POST1:
       | self.practitioners->includes(p) and self.practitioners->size() = self.practitioners@pre->size() + 1
105          Ocl.post("C_ALLOC_POST1", practitioners.contains(practitioner) && practitioners.size() == before + 1,
       | "practitioner must be added");
106      }
107  
108      public void addService(TreatmentItem item) {
109          // OCL: context TreatmentCourse::addService(item : TreatmentItem) pre C_ADD_PRE1: self.status =
       | CourseStatus::PLANNED
110          Ocl.pre("C_ADD_PRE1", status == CourseStatus.PLANNED, "services can only be added before the estimate is
       | agreed");
111          // OCL: context TreatmentCourse::addService(item : TreatmentItem) pre C_ADD_PRE2: not
       | self.items->includes(item)
112          Ocl.pre("C_ADD_PRE2", !items.contains(item), "item is already part of the course");
113          int before = items.size();
114          items.add(item);
115          verifyInvariants();
116          // OCL: context TreatmentCourse::addService(item : TreatmentItem) post C_ADD_POST1: self.items->includes(item)
       | and self.items->size() = self.items@pre->size() + 1
117          Ocl.post("C_ADD_POST1", items.contains(item) && items.size() == before + 1, "item must be added");
118      }
119  
120      /** Estimates the cost (items + insurance surcharges) and works out who pays what. */
121      public BigDecimal estimateCost() {
122          // OCL: context TreatmentCourse::estimateCost() : Money pre C_EST_PRE1: self.status = CourseStatus::PLANNED
123          Ocl.pre("C_EST_PRE1", status == CourseStatus.PLANNED, "only a PLANNED course can be estimated");
124          // OCL: context TreatmentCourse::estimateCost() : Money pre C_EST_PRE2: self.practitioners->notEmpty()
125          Ocl.pre("C_EST_PRE2", !practitioners.isEmpty(), "a contact practitioner must be allocated first");
126          // OCL: context TreatmentCourse::estimateCost() : Money pre C_EST_PRE3: self.items->notEmpty()
127          Ocl.pre("C_EST_PRE3", !items.isEmpty(), "at least one service is needed");
128          BigDecimal itemsTotal = Money.ZERO;
129          for (TreatmentItem item : items) itemsTotal = itemsTotal.add(item.calculateCost()); // polymorphic call
130          InsurancePolicy policy = client.getInsurancePolicy();
131          boolean insured = policy != null && policy.isValidOn(startDate);
132          BigDecimal surcharge = insured ? policy.calculateSurcharge(items) : Money.ZERO;
133          BigDecimal total = itemsTotal.add(surcharge);
134          BigDecimal insurer = insured ? policy.calculateCover(total) : Money.ZERO;
135          breakdown = new CostBreakdown(itemsTotal, surcharge, total, insurer, total.subtract(insurer));
136          estimatedCost = total;
137          verifyInvariants();
138          // OCL: context TreatmentCourse::estimateCost() : Money post C_EST_POST1: result = self.items->collect(i |
       | i.calculateCost())->sum() + self.breakdown.surcharge and result = self.estimatedCost
139          Ocl.post("C_EST_POST1", Money.equal(total, itemsTotal.add(breakdown.surcharge())) && Money.equal(total,
       | estimatedCost),
140                  "estimate must equal items plus surcharge");
141          return total;
142      }
143  
144      /** The client agreed the estimate: the course starts and the invoice is created. */
145      public Invoice confirmEstimate() {
146          // OCL: context TreatmentCourse::confirmEstimate() : Invoice pre C_CONF_PRE1: self.status =
       | CourseStatus::PLANNED and not self.estimatedCost.oclIsUndefined()
147          Ocl.pre("C_CONF_PRE1", status == CourseStatus.PLANNED && estimatedCost != null, "an estimate must exist before
       | it can be agreed");
148          // OCL: context TreatmentCourse::confirmEstimate() : Invoice pre C_CONF_PRE2: self.items->exists(i |
       | i.oclIsKindOf(Operation)) implies self.practitioners->exists(p | p.oclIsKindOf(Surgeon))
149          Ocl.pre("C_CONF_PRE2", !hasOperation() || hasSurgeon(), "an operation needs a surgeon on the course");
150          Invoice invoice = new Invoice("INV-" + courseId + "-" + (invoices.size() + 1), breakdown.itemsTotal(),
151                  breakdown.surcharge(), breakdown.insurerShare());
152          invoices.add(invoice);
153          estimateAgreed = true;
154          status = CourseStatus.ACTIVE;
155          verifyInvariants();
156          // OCL: context TreatmentCourse::confirmEstimate() : Invoice post C_CONF_POST1: self.status =
       | CourseStatus::ACTIVE and self.estimateAgreed and self.invoices->includes(result)
157          Ocl.post("C_CONF_POST1", status == CourseStatus.ACTIVE && estimateAgreed && invoices.contains(invoice), "course
       | must be ACTIVE with an invoice");
158          return invoice;
159      }
160  
161      public void changeDuration(LocalDate newEnd) {
162          // OCL: context TreatmentCourse::changeDuration(newEnd : Date) pre C_DUR_PRE1: self.status =
       | CourseStatus::PLANNED or self.status = CourseStatus::ACTIVE
163          Ocl.pre("C_DUR_PRE1", isOpen(), "duration can only be changed on an open course");
164          // OCL: context TreatmentCourse::changeDuration(newEnd : Date) pre C_DUR_PRE2: newEnd > self.startDate
165          Ocl.pre("C_DUR_PRE2", newEnd.isAfter(startDate), "new end date must be after the start date");
166          plannedEndDate = newEnd;
167          verifyInvariants();
168          // OCL: context TreatmentCourse::changeDuration(newEnd : Date) post C_DUR_POST1: self.plannedEndDate = newEnd
169          Ocl.post("C_DUR_POST1", plannedEndDate.equals(newEnd), "planned end date must be updated");
170      }
171  
172      public void cancel() {
173          // OCL: context TreatmentCourse::cancel() pre C_CAN_PRE1: self.status = CourseStatus::PLANNED or self.status =
       | CourseStatus::ACTIVE
174          Ocl.pre("C_CAN_PRE1", isOpen(), "only an open course can be cancelled");
175          status = CourseStatus.CANCELLED;
176          for (Invoice invoice : invoices) invoice.voidInvoice();
177          verifyInvariants();
178          // OCL: context TreatmentCourse::cancel() post C_CAN_POST1: self.status = CourseStatus::CANCELLED
179          Ocl.post("C_CAN_POST1", status == CourseStatus.CANCELLED, "status must be CANCELLED");
180      }
181  
182      /** Re-starts a cancelled treatment that had been agreed before; an additional fee is invoiced. */
183      public Invoice restart() {
184          // OCL: context TreatmentCourse::restart() : Invoice pre C_RST_PRE1: self.status = CourseStatus::CANCELLED and
       | self.estimateAgreed
185          Ocl.pre("C_RST_PRE1", status == CourseStatus.CANCELLED && estimateAgreed, "only a cancelled, previously agreed
       | treatment can be re-started");
186          BigDecimal estimateBefore = estimatedCost;
187          int restartsBefore = restartCount;
188          Invoice fee = new Invoice("INV-" + courseId + "-" + (invoices.size() + 1), RESTART_FEE, Money.ZERO,
       | Money.ZERO);
189          invoices.add(fee);
190          estimatedCost = estimatedCost.add(RESTART_FEE);
191          restartCount++;
192          status = CourseStatus.ACTIVE;
193          verifyInvariants();
194          // OCL: context TreatmentCourse::restart() : Invoice post C_RST_POST1: self.status = CourseStatus::ACTIVE and
       | self.restartCount = self.restartCount@pre + 1 and self.estimatedCost = self.estimatedCost@pre + TreatmentCourse::RESTART_FEE
195          Ocl.post("C_RST_POST1", status == CourseStatus.ACTIVE && restartCount == restartsBefore + 1
196                  && Money.equal(estimatedCost, estimateBefore.add(RESTART_FEE)), "restart must add the extra fee");
197          return fee;
198      }
199  
200      /** Records the final cost and completion date at the end of the treatment. */
201      public void complete(BigDecimal cost, LocalDate date) {
202          // OCL: context TreatmentCourse::complete(cost : Money, date : Date) pre C_COM_PRE1: self.status =
       | CourseStatus::ACTIVE
203          Ocl.pre("C_COM_PRE1", status == CourseStatus.ACTIVE, "only an ACTIVE course can be completed");
204          // OCL: context TreatmentCourse::complete(cost : Money, date : Date) pre C_COM_PRE2: cost >= 0
205          Ocl.pre("C_COM_PRE2", cost.signum() >= 0, "final cost must not be negative");
206          // OCL: context TreatmentCourse::complete(cost : Money, date : Date) pre C_COM_PRE3: date >= self.startDate
207          Ocl.pre("C_COM_PRE3", !date.isBefore(startDate), "completion date must not be before the start date");
208          finalCost = Money.round(cost);
209          completionDate = date;
210          status = CourseStatus.COMPLETED;
211          verifyInvariants();
212          // OCL: context TreatmentCourse::complete(cost : Money, date : Date) post C_COM_POST1: self.status =
       | CourseStatus::COMPLETED and self.finalCost = cost and self.completionDate = date
213          Ocl.post("C_COM_POST1", status == CourseStatus.COMPLETED && Money.equal(finalCost, cost) &&
       | completionDate.equals(date),
214                  "final cost and date must be stored");
215      }
216  
217      /** Attaches a (repeat) prescription to a running course, after the allergy check. */
218      public void attachPrescription(Prescription prescription) {
219          // OCL: context TreatmentCourse::attachPrescription(p : Prescription) pre C_RX_PRE1: self.status =
       | CourseStatus::ACTIVE
220          Ocl.pre("C_RX_PRE1", status == CourseStatus.ACTIVE, "prescriptions can only be issued on an ACTIVE course");
221          // OCL: context TreatmentCourse::attachPrescription(p : Prescription) pre C_RX_PRE2: not
       | self.client.medicalRecord.allergies->includes(p.activeSubstance)
222          Ocl.pre("C_RX_PRE2", !client.getMedicalRecord().isAllergicTo(prescription.getActiveSubstance()),
223                  "client is allergic to " + prescription.getActiveSubstance());
224          int before = items.size();
225          items.add(prescription);
226          verifyInvariants();
227          // OCL: context TreatmentCourse::attachPrescription(p : Prescription) post C_RX_POST1: self.items->includes(p)
       | and self.items->size() = self.items@pre->size() + 1
228          Ocl.post("C_RX_POST1", items.contains(prescription) && items.size() == before + 1, "prescription must be
       | attached");
229      }
230  }

lhm/model/TreatmentItem.java
  1  package lhm.model;
  2  
  3  import lhm.ocl.Ocl;
  4  
  5  import java.math.BigDecimal;
  6  import java.util.Objects;
  7  
  8  /**
  9   * Abstract item of a treatment course. Template Method: calculateCost() is fixed here (adds any charge
 10   * made by an external provider) and each subclass supplies its own serviceCost() (polymorphism).
 11   */
 12  public abstract class TreatmentItem {
 13      private final String description;
 14      protected final BigDecimal baseCost;
 15      private BigDecimal externalProviderCharge = Money.ZERO;
 16  
 17      protected TreatmentItem(String description, BigDecimal baseCost) {
 18          // OCL: context TreatmentItem inv I_INV1: self.baseCost >= 0
 19          Ocl.inv("I_INV1", baseCost != null && baseCost.signum() >= 0, "baseCost must be >= 0");
 20          this.description = Objects.requireNonNull(description);
 21          this.baseCost = Money.round(baseCost);
 22      }
 23  
 24      public String getDescription() { return description; }
 25      public BigDecimal getBaseCost() { return baseCost; }
 26      public BigDecimal getExternalProviderCharge() { return externalProviderCharge; }
 27  
 28      /** Services bought from another hospital carry an additional charge set by that provider. */
 29      public void setExternalProviderCharge(BigDecimal charge) {
 30          // OCL: context TreatmentItem inv I_INV2: self.externalProviderCharge >= 0
 31          Ocl.inv("I_INV2", charge != null && charge.signum() >= 0, "external charge must be >= 0");
 32          this.externalProviderCharge = Money.round(charge);
 33      }
 34  
 35      /** Cost of the service itself, worked out by each subclass. */
 36      protected abstract BigDecimal serviceCost();
 37  
 38      public final BigDecimal calculateCost() { return Money.round(serviceCost().add(externalProviderCharge)); }
 39  }

lhm/model/Vaccination.java
  1  package lhm.model;
  2  
  3  import java.math.BigDecimal;
  4  
  5  public class Vaccination extends TreatmentItem {
  6      private final BigDecimal variableFee; // "variable additional fee" from the case study
  7  
  8      public Vaccination(String description, BigDecimal baseCost, BigDecimal variableFee) {
  9          super(description, baseCost);
 10          this.variableFee = Money.round(variableFee);
 11      }
 12  
 13      @Override
 14      protected BigDecimal serviceCost() { return baseCost.add(variableFee); }
 15  }

lhm/notification/AbstractChannel.java
  1  package lhm.notification;
  2  
  3  import java.util.*;
  4  
  5  /** Shared behaviour of the concrete channels: validation of the recipient and the outbox. */
  6  abstract class AbstractChannel implements NotificationChannel {
  7      private final List<String> outbox = new ArrayList<>();
  8  
  9      @Override
 10      public boolean deliver(String recipient, String subject, String body) {
 11          if (recipient == null || recipient.isBlank()) return false;
 12          outbox.add(format(recipient, subject, body));
 13          return true;
 14      }
 15  
 16      protected abstract String format(String recipient, String subject, String body);
 17  
 18      @Override
 19      public List<String> getOutbox() { return Collections.unmodifiableList(outbox); }
 20  }

lhm/notification/AppointmentNotification.java
  1  package lhm.notification;
  2  
  3  import lhm.model.Appointment;
  4  
  5  public class AppointmentNotification extends Notification {
  6      private final Appointment appointment;
  7  
  8      public AppointmentNotification(NotificationChannel channel, String recipient, Appointment appointment) {
  9          super(channel, recipient);
 10          this.appointment = appointment;
 11      }
 12  
 13      @Override protected String subject() { return "Appointment " + appointment.getAppointmentId(); }
 14  
 15      @Override protected String compose(String message) {
 16          return "[" + appointment.getMode() + " " + appointment.getDateTime() + "] " + message;
 17      }
 18  }

lhm/notification/ChannelType.java
  1  package lhm.notification;
  2  
  3  public enum ChannelType { EMAIL, SMS, PORTAL }

lhm/notification/EmailChannel.java
  1  package lhm.notification;
  2  
  3  public class EmailChannel extends AbstractChannel {
  4      private final String smtpServer;
  5  
  6      public EmailChannel(String smtpServer) { this.smtpServer = smtpServer; }
  7  
  8      @Override public String name() { return "EMAIL"; }
  9  
 10      @Override
 11      protected String format(String recipient, String subject, String body) {
 12          return "EMAIL via " + smtpServer + " to " + recipient + " | " + subject + " | " + body;
 13      }
 14  }

lhm/notification/Notification.java
  1  package lhm.notification;
  2  
  3  import java.time.LocalDateTime;
  4  import java.util.Objects;
  5  
  6  /**
  7   * Bridge "Abstraction": WHAT is sent (appointment, treatment update, prescription). It holds a reference
  8   * to a NotificationChannel (the bridge) and never knows which concrete channel it is using.
  9   */
 10  public abstract class Notification {
 11      protected NotificationChannel channel;
 12      protected final String recipient;
 13      private String message;
 14      private LocalDateTime sentAt;
 15  
 16      protected Notification(NotificationChannel channel, String recipient) {
 17          this.channel = Objects.requireNonNull(channel);
 18          this.recipient = recipient;
 19      }
 20  
 21      public void setChannel(NotificationChannel channel) { this.channel = Objects.requireNonNull(channel); }
 22  
 23      protected abstract String subject();
 24  
 25      /** Refined abstractions can add type specific text to the message. */
 26      protected String compose(String message) { return message; }
 27  
 28      public boolean send(String message) {
 29          this.message = message;
 30          boolean delivered = channel.deliver(recipient, subject(), compose(message));
 31          if (delivered) sentAt = LocalDateTime.now();
 32          return delivered;
 33      }
 34  
 35      public String getRecipient() { return recipient; }
 36      public String getMessage() { return message; }
 37      public String getChannelName() { return channel.name(); }
 38      public LocalDateTime getSentAt() { return sentAt; }
 39  }

lhm/notification/NotificationChannel.java
  1  package lhm.notification;
  2  
  3  /** Bridge "Implementor": HOW a message is delivered. New channels implement this interface only. */
  4  public interface NotificationChannel {
  5      /** Delivers the message; returns false if it could not be delivered. */
  6      boolean deliver(String recipient, String subject, String body);
  7  
  8      String name();
  9  
 10      /** Messages delivered so far (the prototype simulates delivery by recording it). */
 11      java.util.List<String> getOutbox();
 12  }

lhm/notification/PatientPortalChannel.java
  1  package lhm.notification;
  2  
  3  public class PatientPortalChannel extends AbstractChannel {
  4      private final String portalEndpoint;
  5  
  6      public PatientPortalChannel(String portalEndpoint) { this.portalEndpoint = portalEndpoint; }
  7  
  8      @Override public String name() { return "PORTAL"; }
  9  
 10      @Override
 11      protected String format(String recipient, String subject, String body) {
 12          return "PORTAL " + portalEndpoint + " for " + recipient + " | " + subject + " | " + body;
 13      }
 14  }

lhm/notification/PrescriptionNotification.java
  1  package lhm.notification;
  2  
  3  import lhm.model.Prescription;
  4  
  5  public class PrescriptionNotification extends Notification {
  6      private final Prescription prescription;
  7  
  8      public PrescriptionNotification(NotificationChannel channel, String recipient, Prescription prescription) {
  9          super(channel, recipient);
 10          this.prescription = prescription;
 11      }
 12  
 13      @Override protected String subject() { return "Prescription " + prescription.getPrescriptionId(); }
 14  
 15      @Override protected String compose(String message) {
 16          return "[" + prescription.getActiveSubstance() + ", collect at any surgery] " + message;
 17      }
 18  }

lhm/notification/SmsChannel.java
  1  package lhm.notification;
  2  
  3  public class SmsChannel extends AbstractChannel {
  4      private final String gatewayUrl;
  5  
  6      public SmsChannel(String gatewayUrl) { this.gatewayUrl = gatewayUrl; }
  7  
  8      @Override public String name() { return "SMS"; }
  9  
 10      @Override
 11      protected String format(String recipient, String subject, String body) {
 12          // an SMS has no subject line
 13          return "SMS via " + gatewayUrl + " to " + recipient + " | " + body;
 14      }
 15  }

lhm/notification/TreatmentUpdateNotification.java
  1  package lhm.notification;
  2  
  3  import lhm.model.TreatmentCourse;
  4  
  5  public class TreatmentUpdateNotification extends Notification {
  6      private final TreatmentCourse course;
  7  
  8      public TreatmentUpdateNotification(NotificationChannel channel, String recipient, TreatmentCourse course) {
  9          super(channel, recipient);
 10          this.course = course;
 11      }
 12  
 13      public TreatmentCourse getCourse() { return course; }
 14  
 15      @Override protected String subject() { return "Treatment course " + course.getCourseId(); }
 16  
 17      @Override protected String compose(String message) { return "[" + course.getStatus() + "] " + message; }
 18  }

lhm/system/SeedData.java
  1  package lhm.system;
  2  
  3  import lhm.model.*;
  4  
  5  import java.time.LocalDate;
  6  
  7  /** Creates the test / demonstration data used by the demo and by the tests. */
  8  public final class SeedData {
  9      /** Everything the seed creates, so that callers can refer to it by name. */
 10      public record Seed(Client amelia, Client ben, Client chloe, Surgeon drHassan, Surgeon drOkafor, Consultant drLee,
 11                         InsurancePolicy safeLife) { }
 12  
 13      private SeedData() { }
 14  
 15      public static Seed populate(TreatmentSystem system) {
 16          Surgeon hassan = new Surgeon("P-001", "Dr Amira Hassan", "a.hassan@lhm.example");
 17          Surgeon okafor = new Surgeon("P-002", "Dr Tunde Okafor", "t.okafor@lhm.example");
 18          Consultant lee = new Consultant("P-003", "Dr Mei Lee", "m.lee@lhm.example");
 19          system.registerPractitioner(hassan);
 20          system.registerPractitioner(okafor);
 21          system.registerPractitioner(lee);
 22  
 23          // insured client with an allergy and some history
 24          Client amelia = system.registerClient("Amelia Clarke", "amelia.clarke@example.com");
 25          amelia.getMedicalRecord().addAllergy("Penicillin");
 26          amelia.getMedicalRecord().addEntry(new MedicalEntry("Vaccination", LocalDate.of(2024, 3, 12), "Influenza
        | vaccine"));
 27          amelia.getMedicalRecord().addEntry(new MedicalEntry("Operation", LocalDate.of(2025, 6, 2), "Appendectomy"));
 28          amelia.getMedicalRecord().addEntry(new MedicalEntry("Consultation", LocalDate.of(2026, 1, 20), "Knee pain
        | check-up"));
 29          InsurancePolicy safeLife = new InsurancePolicy("SL-100234", "SafeLife Insurance", new
        | java.math.BigDecimal("80"), LocalDate.of(2027, 12, 31))
 30                  .addSurchargeRule(Operation.class, "10")
 31                  .addSurchargeRule(Medicine.class, "5");
 32          system.assignInsurancePolicy(amelia.getClientId(), safeLife);
 33  
 34          // self-funded client
 35          Client ben = system.registerClient("Ben Okoye", "07700 900123");
 36          ben.getMedicalRecord().addEntry(new MedicalEntry("Vaccination", LocalDate.of(2025, 9, 1), "Tetanus booster"));
 37  
 38          // client whose policy has expired
 39          Client chloe = system.registerClient("Chloe Martin", "chloe.martin@example.com");
 40          system.assignInsurancePolicy(chloe.getClientId(),
 41                  new InsurancePolicy("SL-099871", "SafeLife Insurance", new java.math.BigDecimal("80"),
        | LocalDate.of(2025, 12, 31)));
 42  
 43          return new Seed(amelia, ben, chloe, hassan, okafor, lee, safeLife);
 44      }
 45  }

lhm/system/TreatmentSystem.java
  1  package lhm.system;
  2  
  3  import lhm.model.*;
  4  import lhm.notification.*;
  5  import lhm.ocl.Ocl;
  6  
  7  import java.math.BigDecimal;
  8  import java.time.Clock;
  9  import java.time.LocalDate;
 10  import java.time.LocalDateTime;
 11  import java.util.*;
 12  
 13  /**
 14   * The single entry point of the system (Facade / "system class" of the class diagram). Users and other
 15   * components only talk to this class, so the classes behind it can change without affecting them.
 16   * The Clock is injected so that tests can use a fixed date.
 17   */
 18  public class TreatmentSystem {
 19      private final Clock clock;
 20      private final Map<String, Client> clients = new LinkedHashMap<>();
 21      private final Map<String, Practitioner> practitioners = new LinkedHashMap<>();
 22      private final Map<String, TreatmentCourse> courses = new LinkedHashMap<>();
 23      private final Map<String, Appointment> appointments = new LinkedHashMap<>();
 24      private final List<Notification> sentNotifications = new ArrayList<>();
 25      private final Map<ChannelType, NotificationChannel> channels = new EnumMap<>(ChannelType.class);
 26      private int clientSeq, courseSeq, appointmentSeq;
 27  
 28      public TreatmentSystem(Clock clock) {
 29          this.clock = Objects.requireNonNull(clock);
 30          channels.put(ChannelType.EMAIL, new EmailChannel("smtp.lhm.example"));
 31          channels.put(ChannelType.SMS, new SmsChannel("https://sms.lhm.example/api"));
 32          channels.put(ChannelType.PORTAL, new PatientPortalChannel("https://portal.lhm.example/inbox"));
 33      }
 34  
 35      // ------------------------------------------------------------ set-up
 36      public void registerChannel(ChannelType type, NotificationChannel channel) { channels.put(type, channel); }
 37      public NotificationChannel channel(ChannelType type) { return channels.get(type); }
 38      public void registerPractitioner(Practitioner p) { practitioners.put(p.getPractitionerId(), p); }
 39      public Collection<Client> getClients() { return Collections.unmodifiableCollection(clients.values()); }
 40  
 41      public Client registerClient(String fullName, String contact) {
 42          // OCL: context TreatmentSystem::registerClient(fullName : String, contact : String) : Client pre S_REG_PRE1:
        | fullName.size() > 0
 43          Ocl.pre("S_REG_PRE1", fullName != null && !fullName.isBlank(), "client name must not be blank");
 44          int before = clients.size();
 45          Client client = new Client(String.format("C-%03d", ++clientSeq), fullName, contact);
 46          clients.put(client.getClientId(), client);
 47          // OCL: context TreatmentSystem::registerClient(fullName : String, contact : String) : Client post S_REG_POST1:
        | self.clients->size() = self.clients@pre->size() + 1 and self.clients->includes(result)
 48          Ocl.post("S_REG_POST1", clients.size() == before + 1 && clients.containsValue(client), "client must be
        | registered");
 49          return client;
 50      }
 51  
 52      /** Step 1 / alternative 2a: find the client by contact, or register a new one. */
 53      public Client findOrRegisterClient(String fullName, String contact) {
 54          return clients.values().stream().filter(c -> c.getContact().equals(contact)).findFirst()
 55                  .orElseGet(() -> registerClient(fullName, contact));
 56      }
 57  
 58      public void assignInsurancePolicy(String clientId, InsurancePolicy policy) {
        | client(clientId).setInsurancePolicy(policy); }
 59  
 60      // ------------------------------------------------------ look-up helpers
 61      private Client client(String clientId) {
 62          Client c = clients.get(clientId);
 63          // OCL: context TreatmentSystem::requestAppointment(clientId : String, mode : Mode) : Appointment pre
        | S_CLIENT_PRE1: self.clients->exists(c | c.clientId = clientId)
 64          Ocl.pre("S_CLIENT_PRE1", c != null, "unknown client " + clientId);
 65          return c;
 66      }
 67  
 68      private TreatmentCourse course(String courseId) {
 69          TreatmentCourse c = courses.get(courseId);
 70          // OCL: context TreatmentSystem::estimateCost(courseId : String) : Money pre S_COURSE_PRE1:
        | self.courses->exists(c | c.courseId = courseId)
 71          Ocl.pre("S_COURSE_PRE1", c != null, "unknown course " + courseId);
 72          return c;
 73      }
 74  
 75      private Practitioner practitioner(String practitionerId) {
 76          Practitioner p = practitioners.get(practitionerId);
 77          // OCL: context TreatmentSystem::allocatePractitioner(courseId : String, practId : String) pre S_PRACT_PRE1:
        | self.practitioners->exists(p | p.practitionerId = practId)
 78          Ocl.pre("S_PRACT_PRE1", p != null, "unknown practitioner " + practitionerId);
 79          return p;
 80      }
 81  
 82      // ------------------------------------------------------ use case steps
 83      public Appointment requestAppointment(String clientId, Mode mode) {
 84          Client client = client(clientId);
 85          Appointment a = new Appointment(String.format("A-%03d", ++appointmentSeq), client, LocalDateTime.now(clock),
        | mode);
 86          client.addAppointment(a);
 87          appointments.put(a.getAppointmentId(), a);
 88          ChannelType type = mode == Mode.ONLINE ? ChannelType.PORTAL : ChannelType.SMS;
 89          record(new AppointmentNotification(channels.get(type), client.getContact(), a), "Your appointment request has
        | been recorded");
 90          return a;
 91      }
 92  
 93      public void confirmAppointment(String appointmentId) {
 94          Appointment a = appointments.get(appointmentId);
 95          // OCL: context TreatmentSystem::confirmAppointment(appointmentId : String) pre S_APPT_PRE1:
        | self.appointments->exists(a | a.appointmentId = appointmentId)
 96          Ocl.pre("S_APPT_PRE1", a != null, "unknown appointment " + appointmentId);
 97          a.confirm();
 98          record(new AppointmentNotification(channels.get(ChannelType.EMAIL), a.getClient().getContact(), a), "Your
        | appointment is confirmed");
 99      }
100  
101      public MedicalRecord retrieveMedicalHistory(String clientId) { return client(clientId).getMedicalRecord(); }
102  
103      /** The "printed" history: grouped by category and time interval, with an allergy alert (steps 2-3). */
104      public String printHistory(String clientId, LocalDate from, LocalDate to) {
105          Client c = client(clientId);
106          StringBuilder sb = new StringBuilder("Medical history of " + c.getFullName() + " (" + from + " to " + to +
       | ")\n");
107          Map<String, List<MedicalEntry>> grouped = c.getMedicalRecord().groupedByCategory(from, to);
108          if (grouped.isEmpty()) sb.append("  (no entries)\n");
109          grouped.forEach((category, list) -> {
110              sb.append("  ").append(category).append(":\n");
111              for (MedicalEntry e : list) sb.append("    ").append(e.date()).append("
       | ").append(e.description()).append('\n');
112          });
113          if (!c.getMedicalRecord().getAllergies().isEmpty()) {
114              sb.append("  ALLERGY ALERT: ").append(String.join(", ", c.getMedicalRecord().getAllergies())).append('\n');
115          }
116          return sb.toString();
117      }
118  
119      public TreatmentCourse startTreatmentCourse(String clientId, LocalDate plannedEnd) {
120          Client client = client(clientId);
121          TreatmentCourse course = new TreatmentCourse(String.format("TC-%04d", ++courseSeq), client,
       | LocalDate.now(clock), plannedEnd);
122          courses.put(course.getCourseId(), course);
123          return course;
124      }
125  
126      public void allocatePractitioner(String courseId, String practitionerId) {
127          TreatmentCourse course = course(courseId);
128          Practitioner p = practitioner(practitionerId);
129          course.allocatePractitioner(p);
130          notifyParticipants(course, "Practitioner " + p.getName() + " (" + p.role() + ") allocated");
131      }
132  
133      public void addService(String courseId, TreatmentItem item) { course(courseId).addService(item); }
134  
135      public BigDecimal estimateCost(String courseId) { return course(courseId).estimateCost(); }
136  
137      /** The insurer's share of the estimate (zero for a self-funded client). */
138      public BigDecimal calculateInsuranceCover(String courseId) {
139          TreatmentCourse course = course(courseId);
140          // OCL: context TreatmentSystem::calculateInsuranceCover(courseId : String) : Money pre S_COVER_PRE1:
       | self.courses->any(c | c.courseId = courseId).breakdown.oclIsUndefined() = false
141          Ocl.pre("S_COVER_PRE1", course.getBreakdown() != null, "estimate the cost first");
142          return course.getBreakdown().insurerShare();
143      }
144  
145      /** Step 6: the client agrees (course starts, invoice created) or rejects (course cancelled). */
146      public boolean agreeEstimate(String courseId, boolean accepted) {
147          TreatmentCourse course = course(courseId);
148          if (accepted) {
149              course.confirmEstimate();
150              notifyParticipants(course, "Treatment course started");
151          } else {
152              course.cancel();
153              notifyParticipants(course, "Estimate declined, course cancelled");
154          }
155          return accepted;
156      }
157  
158      public void sendNotification(String courseId, String recipient, String message) {
159          sendNotification(courseId, recipient, message, ChannelType.EMAIL);
160      }
161  
162      public void sendNotification(String courseId, String recipient, String message, ChannelType type) {
163          record(new TreatmentUpdateNotification(channels.get(type), recipient, course(courseId)), message);
164      }
165  
166      // ---------------------------------------------------- prescriptions
167      /** Practitioner issues a (repeat) prescription on a running course (allergy check inside the course). */
168      public void issuePrescription(String courseId, Prescription prescription) {
169          TreatmentCourse course = course(courseId);
170          course.attachPrescription(prescription);
171          record(new PrescriptionNotification(channels.get(ChannelType.PORTAL), course.getClient().getContact(),
       | prescription),
172                  "Prescription issued");
173      }
174  
175      /** Produces the next repeat prescription of the course (the latest ACTIVE repeat prescription is repeated). */
176      public Prescription generateRepeatPrescription(String courseId) {
177          TreatmentCourse course = course(courseId);
178          RepeatPrescription latest = null;
179          for (Prescription p : course.getPrescriptions()) {
180              if (p instanceof RepeatPrescription rp && rp.getStatus() == PrescriptionStatus.ACTIVE) latest = rp;
181          }
182          // OCL: context TreatmentSystem::generateRepeatPrescription(courseId : String) : Prescription pre S_RX_PRE1:
       | self.courses->any(c | c.courseId = courseId).items->exists(i | i.oclIsKindOf(RepeatPrescription) and
       | i.oclAsType(RepeatPrescription).status = PrescriptionStatus::ACTIVE)
183          Ocl.pre("S_RX_PRE1", latest != null, "no active repeat prescription on course " + courseId);
184          RepeatPrescription next = latest.generateNext();
185          issuePrescription(courseId, next);
186          return next;
187      }
188  
189      public void suspendPrescription(String courseId, String prescriptionId) { findPrescription(courseId,
       | prescriptionId).suspend(); }
190  
191      public void cancelPrescription(String courseId, String prescriptionId) { findPrescription(courseId,
       | prescriptionId).cancel(); }
192  
193      private Prescription findPrescription(String courseId, String prescriptionId) {
194          Prescription found = course(courseId).getPrescriptions().stream()
195                  .filter(p -> p.getPrescriptionId().equals(prescriptionId)).findFirst().orElse(null);
196          // OCL: context TreatmentSystem::suspendPrescription(courseId : String, prescId : String) pre S_RX_PRE2:
       | self.courses->any(c | c.courseId = courseId).items->exists(i | i.oclIsKindOf(Prescription) and
       | i.oclAsType(Prescription).prescriptionId = prescId)
197          Ocl.pre("S_RX_PRE2", found != null, "unknown prescription " + prescriptionId);
198          return found;
199      }
200  
201      // ---------------------------------------------- edit, cancel, restart
202      public void changeDuration(String courseId, LocalDate newEnd) {
203          TreatmentCourse course = course(courseId);
204          course.changeDuration(newEnd);
205          notifyParticipants(course, "Planned end date changed to " + newEnd);
206      }
207  
208      public void cancelTreatment(String courseId) {
209          TreatmentCourse course = course(courseId);
210          course.cancel();
211          notifyParticipants(course, "Treatment cancelled");
212      }
213  
214      public Invoice restartTreatment(String courseId) {
215          TreatmentCourse course = course(courseId);
216          Invoice fee = course.restart();
217          notifyParticipants(course, "Treatment re-started, extra fee " + fee.calculateTotal());
218          return fee;
219      }
220  
221      public void recordCompletion(String courseId, BigDecimal finalCost, LocalDate date) {
222          TreatmentCourse course = course(courseId);
223          course.complete(finalCost, date);
224          notifyParticipants(course, "Treatment completed, final cost " + finalCost);
225      }
226  
227      /** Full list of courses for the site manager. */
228      public List<TreatmentCourse> listTreatmentCourses() {
229          List<TreatmentCourse> result = List.copyOf(courses.values());
230          // OCL: context TreatmentSystem::listTreatmentCourses() : Sequence(TreatmentCourse) post S_LIST_POST1:
       | result->size() = self.courses->size()
231          Ocl.post("S_LIST_POST1", result.size() == courses.size(), "list must contain every course");
232          return result;
233      }
234  
235      // --------------------------------------------------------- notifications
236      public List<Notification> getSentNotifications() { return Collections.unmodifiableList(sentNotifications); }
237  
238      public List<Notification> getNotificationsFor(String courseId) {
239          List<Notification> result = new ArrayList<>();
240          for (Notification n : sentNotifications) {
241              if (n instanceof TreatmentUpdateNotification t && t.getCourse().getCourseId().equals(courseId))
       | result.add(n);
242          }
243          return result;
244      }
245  
246      /** Tells the client (by portal) and every allocated practitioner (by e-mail). */
247      private void notifyParticipants(TreatmentCourse course, String message) {
248          record(new TreatmentUpdateNotification(channels.get(ChannelType.PORTAL), course.getClient().getContact(),
       | course), message);
249          for (Practitioner p : course.getPractitioners()) {
250              record(new TreatmentUpdateNotification(channels.get(ChannelType.EMAIL), p.getContact(), course), message);
251          }
252      }
253  
254      private void record(Notification notification, String message) {
255          notification.send(message);
256          sentNotifications.add(notification);
257      }
258  }

lhm/app/Main.java
  1  package lhm.app;
  2  
  3  import lhm.model.*;
  4  import lhm.ocl.OclViolation;
  5  import lhm.system.SeedData;
  6  import lhm.system.SeedData.Seed;
  7  import lhm.system.TreatmentSystem;
  8  
  9  import java.time.*;
 10  
 11  /** Console demonstration of the use case "Manage Treatment Course" (no GUI is required). */
 12  public class Main {
 13      public static void main(String[] args) {
 14          // fixed clock so that the output is the same on every run
 15          Clock clock = Clock.fixed(Instant.parse("2026-12-01T09:00:00Z"), ZoneOffset.UTC);
 16          TreatmentSystem sys = new TreatmentSystem(clock);
 17          Seed seed = SeedData.populate(sys);
 18          String amelia = seed.amelia().getClientId();
 19  
 20          step("1. Client requests an appointment (on-line) and it is confirmed");
 21          Appointment appointment = sys.requestAppointment(amelia, Mode.ONLINE);
 22          sys.confirmAppointment(appointment.getAppointmentId());
 23          System.out.println("Appointment " + appointment.getAppointmentId() + " confirmed = " +
        | appointment.isConfirmed());
 24  
 25          step("2-3. Retrieve and print the medical history (grouped by category), allergy analysis");
 26          System.out.print(sys.printHistory(amelia, LocalDate.of(2020, 1, 1), LocalDate.of(2026, 12, 1)));
 27  
 28          step("4. Start the treatment course, allocate practitioners, choose the services");
 29          TreatmentCourse course = sys.startTreatmentCourse(amelia, LocalDate.of(2027, 2, 1));
 30          String id = course.getCourseId();
 31          sys.allocatePractitioner(id, seed.drHassan().getPractitionerId());
 32          sys.allocatePractitioner(id, seed.drLee().getPractitionerId());
 33          sys.addService(id, new Consultation("Pre-operative consultation", Money.of("150.00"), 1));
 34          sys.addService(id, new Operation("Knee arthroscopy", Money.of("2000.00"), Money.of("500.00")));
 35          sys.addService(id, new Medicine("Ibuprofen 400mg tablets", Money.of("4.00"), 3, "ibuprofen"));
 36          System.out.println("Course " + id + " with " + course.getItems().size() + " services, contact practitioner: "
 37                  + course.getContactPractitioner().getName());
 38  
 39          step("5. Estimate the cost (SafeLife policy: 80% cover, surcharges on operations and medicine)");
 40          System.out.println("Estimated total   : " + sys.estimateCost(id));
 41          CostBreakdown b = course.getBreakdown();
 42          System.out.println("  items " + b.itemsTotal() + " + surcharge " + b.surcharge() + " = " + b.total());
 43          System.out.println("  insurer pays " + sys.calculateInsuranceCover(id) + ", client pays " + b.clientShare());
 44  
 45          step("6-7. Client agrees: course starts, invoice created, notifications sent");
 46          sys.agreeEstimate(id, true);
 47          System.out.println("Status = " + course.getStatus() + ", invoice " + course.getInvoices().get(0).getInvoiceId()
 48                  + " total " + course.getInvoices().get(0).calculateTotal());
 49          sys.getNotificationsFor(id).forEach(n -> System.out.println("  " + n.getChannelName() + " -> " +
        | n.getRecipient() + ": " + n.getMessage()));
 50  
 51          step("7a. Repeat prescriptions (allergy check, automatic repeat, suspend, cancel)");
 52          try {
 53              sys.issuePrescription(id, new Prescription("RX-0", "Penicillin V", "penicillin", Money.of("5.00")));
 54          } catch (OclViolation e) {
 55              System.out.println("Rejected: " + e.getMessage());
 56          }
 57          sys.issuePrescription(id, new RepeatPrescription("RX-1", "Ibuprofen repeat", "ibuprofen", Money.of("5.00"),
 58                  LocalDate.of(2026, 12, 15), 14));
 59          Prescription next = sys.generateRepeatPrescription(id);
 60          System.out.println("Generated repeat prescription " + next.getPrescriptionId() + " status " + next.getStatus()
 61                  + " collectable=" + next.isCollectable());
 62          sys.suspendPrescription(id, next.getPrescriptionId());
 63          System.out.println("After suspend: " + next.getStatus() + " collectable=" + next.isCollectable());
 64          sys.cancelPrescription(id, next.getPrescriptionId());
 65          System.out.println("After cancel : " + next.getStatus());
 66  
 67          step("7b. Change the duration during the treatment");
 68          sys.changeDuration(id, LocalDate.of(2027, 3, 1));
 69          System.out.println("Planned end date = " + course.getPlannedEndDate());
 70  
 71          step("8. Record the final cost and completion date");
 72          sys.recordCompletion(id, Money.of("2800.00"), LocalDate.of(2027, 2, 20));
 73          System.out.println("Status = " + course.getStatus() + ", final cost " + course.getFinalCost() + ", completed "
        | + course.getCompletionDate());
 74  
 75          step("Alternative 6a: self-funded client rejects the estimate");
 76          TreatmentCourse c2 = sys.startTreatmentCourse(seed.ben().getClientId(), LocalDate.of(2027, 1, 15));
 77          sys.allocatePractitioner(c2.getCourseId(), seed.drLee().getPractitionerId());
 78          sys.addService(c2.getCourseId(), new Vaccination("Tetanus booster", Money.of("45.00"), Money.of("15.00")));
 79          System.out.println("Estimate " + sys.estimateCost(c2.getCourseId()) + ", insurer share " +
        | sys.calculateInsuranceCover(c2.getCourseId()));
 80          sys.agreeEstimate(c2.getCourseId(), false);
 81          System.out.println("Status = " + c2.getStatus());
 82  
 83          step("Alternative 7b: cancel and re-start an agreed treatment (extra fee)");
 84          TreatmentCourse c3 = sys.startTreatmentCourse(seed.chloe().getClientId(), LocalDate.of(2027, 1, 31));
 85          sys.allocatePractitioner(c3.getCourseId(), seed.drLee().getPractitionerId());
 86          sys.addService(c3.getCourseId(), new Consultation("Check-up", Money.of("120.00"), 2));
 87          System.out.println("Estimate " + sys.estimateCost(c3.getCourseId()) + " (expired policy, so no cover)");
 88          sys.agreeEstimate(c3.getCourseId(), true);
 89          sys.cancelTreatment(c3.getCourseId());
 90          Invoice fee = sys.restartTreatment(c3.getCourseId());
 91          System.out.println("Re-started: status " + c3.getStatus() + ", restart invoice " + fee.calculateTotal()
 92                  + ", new estimate " + c3.getEstimatedCost());
 93  
 94          step("Site manager: full list of treatment courses");
 95          for (TreatmentCourse c : sys.listTreatmentCourses()) {
 96              System.out.println(c.getCourseId() + "  " + c.getClient().getFullName() + "  " + c.getStatus() + "
        | estimate " + c.getEstimatedCost());
 97          }
 98  
 99          step("Contract check: an operation without a surgeon cannot be agreed");
100          TreatmentCourse c4 = sys.startTreatmentCourse(seed.ben().getClientId(), LocalDate.of(2027, 4, 1));
101          sys.allocatePractitioner(c4.getCourseId(), seed.drLee().getPractitionerId());
102          sys.addService(c4.getCourseId(), new Operation("Hernia repair", Money.of("1800.00"), Money.of("400.00")));
103          sys.estimateCost(c4.getCourseId());
104          try {
105              sys.agreeEstimate(c4.getCourseId(), true);
106          } catch (OclViolation e) {
107              System.out.println("Rejected: " + e.getMessage());
108          }
109      }
110  
111      private static void step(String title) { System.out.println("\n=== " + title + " ==="); }
112  }

lhm/minitest/Assert.java
  1  package lhm.minitest;
  2  
  3  import lhm.ocl.OclViolation;
  4  
  5  import java.math.BigDecimal;
  6  import java.util.Objects;
  7  
  8  /** Assertion helpers with the same names as JUnit 5 so that the tests can be ported by changing imports. */
  9  public final class Assert {
 10      @FunctionalInterface
 11      public interface ThrowingRunnable { void run() throws Exception; }
 12  
 13      private Assert() { }
 14  
 15      public static void assertTrue(boolean condition) { if (!condition) throw new AssertionError("expected true"); }
 16      public static void assertFalse(boolean condition) { if (condition) throw new AssertionError("expected false"); }
 17  
 18      public static void assertEquals(Object expected, Object actual) {
 19          if (!Objects.equals(expected, actual)) throw new AssertionError("expected <" + expected + "> but was <" +
        | actual + ">");
 20      }
 21  
 22      public static void assertNotNull(Object o) { if (o == null) throw new AssertionError("expected a value but was
        | null"); }
 23  
 24      /** Compares money values with compareTo, so that 12.5 and 12.50 are equal. */
 25      public static void assertMoney(String expected, BigDecimal actual) {
 26          if (actual == null || new BigDecimal(expected).compareTo(actual) != 0) {
 27              throw new AssertionError("expected <" + expected + "> but was <" + actual + ">");
 28          }
 29      }
 30  
 31      public static <T extends Throwable> T assertThrows(Class<T> type, ThrowingRunnable code) {
 32          try {
 33              code.run();
 34          } catch (Throwable t) {
 35              if (type.isInstance(t)) return type.cast(t);
 36              throw new AssertionError("expected " + type.getSimpleName() + " but got " + t);
 37          }
 38          throw new AssertionError("expected " + type.getSimpleName() + " but nothing was thrown");
 39      }
 40  
 41      /** Asserts that the code breaks exactly the OCL constraint with the given id. */
 42      public static OclViolation assertOcl(String constraintId, ThrowingRunnable code) {
 43          OclViolation v = assertThrows(OclViolation.class, code);
 44          if (!constraintId.equals(v.getConstraintId())) {
 45              throw new AssertionError("expected constraint " + constraintId + " but " + v.getConstraintId() + " was
        | violated");
 46          }
 47          return v;
 48      }
 49  }

lhm/minitest/BeforeEach.java
  1  package lhm.minitest;
  2  
  3  import java.lang.annotation.*;
  4  
  5  /** Marks a set-up method that runs before every test (same idea as JUnit's @BeforeEach). */
  6  @Retention(RetentionPolicy.RUNTIME)
  7  @Target(ElementType.METHOD)
  8  public @interface BeforeEach { }

lhm/minitest/Test.java
  1  package lhm.minitest;
  2  
  3  import java.lang.annotation.*;
  4  
  5  /** Marks a test method (same idea as JUnit's @Test, but with no external library needed). */
  6  @Retention(RetentionPolicy.RUNTIME)
  7  @Target(ElementType.METHOD)
  8  public @interface Test { }

lhm/minitest/TestRunner.java
  1  package lhm.minitest;
  2  
  3  import java.lang.reflect.*;
  4  import java.util.*;
  5  
  6  /** Finds the @Test methods of the given classes, runs them and prints a summary. */
  7  public final class TestRunner {
  8      private TestRunner() { }
  9  
 10      /** Returns the number of failed tests. */
 11      public static int run(List<Class<?>> testClasses) throws Exception {
 12          int passed = 0;
 13          List<String> failures = new ArrayList<>();
 14          long start = System.nanoTime();
 15          for (Class<?> cls : testClasses) {
 16              System.out.println("\n" + cls.getSimpleName());
 17              List<Method> tests = new ArrayList<>();
 18              List<Method> setUps = new ArrayList<>();
 19              for (Method m : cls.getDeclaredMethods()) {
 20                  if (m.isAnnotationPresent(Test.class)) tests.add(m);
 21                  if (m.isAnnotationPresent(BeforeEach.class)) setUps.add(m);
 22              }
 23              tests.sort(Comparator.comparing(Method::getName));
 24              for (Method test : tests) {
 25                  String name = cls.getSimpleName() + "." + test.getName();
 26                  try {
 27                      Object instance = cls.getDeclaredConstructor().newInstance();
 28                      for (Method setUp : setUps) setUp.invoke(instance);
 29                      test.invoke(instance);
 30                      passed++;
 31                      System.out.println("  PASS  " + test.getName());
 32                  } catch (InvocationTargetException e) {
 33                      failures.add(name + " -> " + e.getCause());
 34                      System.out.println("  FAIL  " + test.getName() + "  " + e.getCause());
 35                  }
 36              }
 37          }
 38          long ms = (System.nanoTime() - start) / 1_000_000;
 39          System.out.println("\n------------------------------------------------------------");
 40          System.out.println("Tests run: " + (passed + failures.size()) + ", passed: " + passed + ", failed: " +
        | failures.size()
 41                  + ", time: " + ms + " ms");
 42          failures.forEach(f -> System.out.println("FAILED: " + f));
 43          return failures.size();
 44      }
 45  }

lhm/tests/AllTests.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.TestRunner;
  4  
  5  import java.util.List;
  6  
  7  /** Entry point: runs every test class. Exit code 0 = all passed, 1 = at least one failure. */
  8  public class AllTests {
  9      public static void main(String[] args) throws Exception {
 10          int failed = TestRunner.run(List.of(ItemCostTest.class, MedicalRecordTest.class, TreatmentCourseTest.class,
 11                  InsuranceTest.class, PrescriptionTest.class, NotificationBridgeTest.class, TreatmentSystemTest.class,
 12                  OclConstraintTest.class));
 13          System.exit(failed == 0 ? 0 : 1);
 14      }
 15  }

lhm/tests/Fixture.java
  1  package lhm.tests;
  2  
  3  import lhm.model.*;
  4  import lhm.system.SeedData;
  5  import lhm.system.SeedData.Seed;
  6  import lhm.system.TreatmentSystem;
  7  
  8  import java.lang.reflect.Field;
  9  import java.time.*;
 10  
 11  /** Shared test set-up: a TreatmentSystem with a fixed clock (2026-12-01) and the seed data. */
 12  public class Fixture {
 13      public static final LocalDate TODAY = LocalDate.of(2026, 12, 1);
 14      public static final LocalDate END = LocalDate.of(2027, 2, 1);
 15  
 16      public TreatmentSystem sys;
 17      public Seed seed;
 18  
 19      public Fixture() {
 20          Clock clock = Clock.fixed(TODAY.atTime(9, 0).toInstant(ZoneOffset.UTC), ZoneOffset.UTC);
 21          sys = new TreatmentSystem(clock);
 22          seed = SeedData.populate(sys);
 23      }
 24  
 25      public static Operation knee() { return new Operation("Knee arthroscopy", Money.of("2000.00"), Money.of("500.00"));
        | }
 26      public static Medicine ibuprofen() { return new Medicine("Ibuprofen", Money.of("4.00"), 3, "ibuprofen"); }
 27      public static Consultation consult() { return new Consultation("Consultation", Money.of("150.00"), 1); }
 28  
 29      /** A PLANNED course for the given client with a surgeon (and optionally a consultant) already allocated. */
 30      public TreatmentCourse plannedCourse(Client client) {
 31          TreatmentCourse c = sys.startTreatmentCourse(client.getClientId(), END);
 32          sys.allocatePractitioner(c.getCourseId(), seed.drHassan().getPractitionerId());
 33          return c;
 34      }
 35  
 36      /** An estimated (but not yet agreed) course for Amelia (insured) with operation + medicine + consultation. */
 37      public TreatmentCourse estimatedAmeliaCourse() {
 38          TreatmentCourse c = plannedCourse(seed.amelia());
 39          sys.addService(c.getCourseId(), consult());
 40          sys.addService(c.getCourseId(), knee());
 41          sys.addService(c.getCourseId(), ibuprofen());
 42          sys.estimateCost(c.getCourseId());
 43          return c;
 44      }
 45  
 46      /** An ACTIVE course (estimate agreed) for Amelia. */
 47      public TreatmentCourse activeAmeliaCourse() {
 48          TreatmentCourse c = estimatedAmeliaCourse();
 49          sys.agreeEstimate(c.getCourseId(), true);
 50          return c;
 51      }
 52  
 53      /** Fault injection: sets a private field so that invariants can be tested although the API prevents the fault. */
 54      public static void force(Object target, String field, Object value) {
 55          try {
 56              Field f = target.getClass().getDeclaredField(field);
 57              f.setAccessible(true);
 58              f.set(target, value);
 59          } catch (ReflectiveOperationException e) {
 60              throw new IllegalStateException(e);
 61          }
 62      }
 63  
 64      /** Fault injection helper: reads a private field. */
 65      @SuppressWarnings("unchecked")
 66      public static <T> T get(Object target, String field) {
 67          try {
 68              Field f = target.getClass().getDeclaredField(field);
 69              f.setAccessible(true);
 70              return (T) f.get(target);
 71          } catch (ReflectiveOperationException e) {
 72              throw new IllegalStateException(e);
 73          }
 74      }
 75  }

lhm/tests/InsuranceTest.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.BeforeEach;
  4  import lhm.minitest.Test;
  5  import lhm.model.*;
  6  
  7  import java.math.BigDecimal;
  8  
  9  import static lhm.minitest.Assert.*;
 10  
 11  /** Tests of costing with insurance (risk R1 of Assignment 1: wrong estimate or surcharge). */
 12  public class InsuranceTest {
 13      private Fixture f;
 14  
 15      @BeforeEach public void setUp() { f = new Fixture(); }
 16  
 17      @Test public void insuredEstimateAddsSurchargesToOperationsAndMedicine() {
 18          TreatmentCourse c = f.estimatedAmeliaCourse();
 19          CostBreakdown b = c.getBreakdown();
 20          assertMoney("2662.00", b.itemsTotal());   // 150 + 2500 + 12
 21          assertMoney("250.60", b.surcharge());     // 10% of 2500 + 5% of 12
 22          assertMoney("2912.60", b.total());
 23          assertMoney("2912.60", c.getEstimatedCost());
 24      }
 25  
 26      @Test public void insurerPaysItsPercentageOfTheBillIncludingSurcharges() {
 27          TreatmentCourse c = f.estimatedAmeliaCourse();
 28          assertMoney("2330.08", f.sys.calculateInsuranceCover(c.getCourseId()));
 29          assertMoney("582.52", c.getBreakdown().clientShare());
 30      }
 31  
 32      @Test public void insurerShareAndClientShareAddUpToTheTotal() {
 33          CostBreakdown b = f.estimatedAmeliaCourse().getBreakdown();
 34          assertMoney("2912.60", b.insurerShare().add(b.clientShare()));
 35      }
 36  
 37      @Test public void selfFundedClientPaysEverything() {
 38          TreatmentCourse c = f.plannedCourse(f.seed.ben());
 39          f.sys.addService(c.getCourseId(), new Vaccination("Tetanus", Money.of("45.00"), Money.of("15.00")));
 40          assertMoney("60.00", f.sys.estimateCost(c.getCourseId()));
 41          assertMoney("0.00", f.sys.calculateInsuranceCover(c.getCourseId()));
 42          assertMoney("60.00", c.getBreakdown().clientShare());
 43      }
 44  
 45      @Test public void expiredPolicyIsIgnored() {
 46          TreatmentCourse c = f.plannedCourse(f.seed.chloe());
 47          f.sys.addService(c.getCourseId(), new Consultation("Check-up", Money.of("120.00"), 2));
 48          assertMoney("240.00", f.sys.estimateCost(c.getCourseId()));
 49          assertMoney("0.00", c.getBreakdown().insurerShare());
 50      }
 51  
 52      @Test public void invoiceCarriesTheInsurerAndClientShares() {
 53          TreatmentCourse c = f.activeAmeliaCourse();
 54          Invoice inv = c.getInvoices().get(0);
 55          assertMoney("2912.60", inv.calculateTotal());
 56          assertMoney("2330.08", inv.getInsurerShare());
 57          assertMoney("582.52", inv.getClientShare());
 58          assertMoney("250.60", inv.getSurcharge());
 59      }
 60  
 61      @Test public void firstMatchingSurchargeRuleWins() {
 62          InsurancePolicy p = new InsurancePolicy("X-1", "Ins", new BigDecimal("50"), Fixture.END)
 63                  .addSurchargeRule(Operation.class, "10")
 64                  .addSurchargeRule(TreatmentItem.class, "99");
 65          Operation op = new Operation("Op", Money.of("100.00"), Money.of("0.00"));
 66          assertMoney("10.00", p.calculateSurcharge(java.util.List.of(op)));
 67      }
 68  
 69      @Test public void itemWithoutARuleHasNoSurcharge() {
 70          InsurancePolicy p = new InsurancePolicy("X-2", "Ins", new BigDecimal("50"), Fixture.END)
 71                  .addSurchargeRule(Operation.class, "10");
 72          assertMoney("0.00", p.calculateSurcharge(java.util.List.of(new Consultation("C", Money.of("100.00"), 1))));
 73      }
 74  
 75      @Test public void coverOfACourseMatchesTheBreakdown() {
 76          TreatmentCourse c = f.estimatedAmeliaCourse();
 77          assertMoney("2330.08", f.seed.safeLife().calculateCover(c));
 78      }
 79  
 80      @Test public void policyValidityIncludesTheLastDay() {
 81          assertTrue(f.seed.safeLife().isValidOn(java.time.LocalDate.of(2027, 12, 31)));
 82          assertFalse(f.seed.safeLife().isValidOn(java.time.LocalDate.of(2028, 1, 1)));
 83      }
 84  
 85      @Test public void fullCoverLeavesNothingForTheClient() {
 86          InsurancePolicy p = new InsurancePolicy("X-3", "Ins", new BigDecimal("100"), Fixture.END);
 87          assertMoney("500.00", p.calculateCover(Money.of("500.00")));
 88      }
 89  
 90      @Test public void roundingUsesHalfUpToTwoDecimals() {
 91          InsurancePolicy p = new InsurancePolicy("X-4", "Ins", new BigDecimal("33"), Fixture.END);
 92          assertMoney("3.30", p.calculateCover(Money.of("10.00")));
 93          assertMoney("0.33", p.calculateCover(Money.of("1.00")));
 94      }
 95  }

lhm/tests/ItemCostTest.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.Test;
  4  import lhm.model.*;
  5  
  6  import java.math.BigDecimal;
  7  import java.time.LocalDate;
  8  import java.util.List;
  9  
 10  import static lhm.minitest.Assert.*;
 11  
 12  /** Unit tests of the TreatmentItem hierarchy: every subclass works out its own cost (polymorphism). */
 13  public class ItemCostTest {
 14      @Test public void operationCostIsBasePlusTheatreFee() {
 15          assertMoney("2500.00", new Operation("Knee", Money.of("2000.00"), Money.of("500.00")).calculateCost());
 16      }
 17  
 18      @Test public void vaccinationCostIsBasePlusVariableFee() {
 19          assertMoney("60.00", new Vaccination("Tetanus", Money.of("45.00"), Money.of("15.00")).calculateCost());
 20      }
 21  
 22      @Test public void consultationCostIsRateTimesHours() {
 23          assertMoney("300.00", new Consultation("Check-up", Money.of("150.00"), 2).calculateCost());
 24      }
 25  
 26      @Test public void medicineCostIsUnitPriceTimesQuantity() {
 27          assertMoney("12.00", new Medicine("Ibuprofen", Money.of("4.00"), 3, "ibuprofen").calculateCost());
 28      }
 29  
 30      @Test public void clinicalReportCostIsBaseCost() {
 31          ClinicalReport r = new ClinicalReport("MRI report", Money.of("80.00"));
 32          r.attach("mri-scan.pdf");
 33          assertMoney("80.00", r.calculateCost());
 34          assertEquals(List.of("mri-scan.pdf"), r.getAttachedDocuments());
 35      }
 36  
 37      @Test public void prescriptionCostIsDispensingFee() {
 38          assertMoney("5.00", new Prescription("RX-1", "Ibuprofen", "ibuprofen", Money.of("5.00")).calculateCost());
 39      }
 40  
 41      @Test public void externalProviderChargeIsAddedToAnyItem() {
 42          Operation op = new Operation("Specialist op", Money.of("1000.00"), Money.of("200.00"));
 43          op.setExternalProviderCharge(Money.of("350.00"));
 44          assertMoney("1550.00", op.calculateCost());
 45      }
 46  
 47      @Test public void polymorphicCallGivesDifferentCostsThroughTheBaseType() {
 48          List<TreatmentItem> items = List.of(new Operation("Op", Money.of("100.00"), Money.of("10.00")),
 49                  new Medicine("Med", Money.of("2.00"), 5, "x"), new Consultation("C", Money.of("50.00"), 2));
 50          BigDecimal total = Money.ZERO;
 51          for (TreatmentItem i : items) total = total.add(i.calculateCost());
 52          assertMoney("220.00", total);
 53      }
 54  
 55      @Test public void repeatPrescriptionGeneratesNextInSeries() {
 56          RepeatPrescription rp = new RepeatPrescription("RX-9", "Repeat", "ibuprofen", Money.of("5.00"),
        | LocalDate.of(2026, 12, 15), 14);
 57          RepeatPrescription next = rp.generateNext();
 58          assertEquals("RX-9/1", next.getPrescriptionId());
 59          assertEquals(LocalDate.of(2026, 12, 29), next.getNextDue());
 60          assertEquals("RX-9/2", next.generateNext().getPrescriptionId());
 61      }
 62  
 63      @Test public void practitionerRolesArePolymorphic() {
 64          Practitioner s = new Surgeon("P-9", "Dr S", "s@x");
 65          Practitioner c = new Consultant("P-8", "Dr C", "c@x");
 66          assertEquals("Surgeon", s.role());
 67          assertEquals("Consultant", c.role());
 68      }
 69  
 70      @Test public void practitionerAvailabilityCanBeBlocked() {
 71          Practitioner s = new Surgeon("P-9", "Dr S", "s@x");
 72          LocalDate day = LocalDate.of(2026, 12, 1);
 73          assertTrue(s.isAvailable(day));
 74          s.markUnavailable(day);
 75          assertFalse(s.isAvailable(day));
 76      }
 77  }

lhm/tests/MedicalRecordTest.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.BeforeEach;
  4  import lhm.minitest.Test;
  5  import lhm.model.MedicalEntry;
  6  import lhm.model.MedicalRecord;
  7  
  8  import java.time.LocalDate;
  9  import java.util.List;
 10  import java.util.Map;
 11  
 12  import static lhm.minitest.Assert.*;
 13  
 14  public class MedicalRecordTest {
 15      private MedicalRecord record;
 16  
 17      @BeforeEach public void setUp() {
 18          record = new MedicalRecord("C-001");
 19          record.addEntry(new MedicalEntry("Vaccination", LocalDate.of(2024, 3, 12), "Flu"));
 20          record.addEntry(new MedicalEntry("Operation", LocalDate.of(2025, 6, 2), "Appendectomy"));
 21          record.addEntry(new MedicalEntry("Vaccination", LocalDate.of(2026, 1, 5), "Tetanus"));
 22          record.addAllergy(" Penicillin ");
 23      }
 24  
 25      @Test public void historyCanBeFilteredByCategoryAndInterval() {
 26          List<MedicalEntry> h = record.getHistory("vaccination", LocalDate.of(2025, 1, 1), LocalDate.of(2026, 12, 1));
 27          assertEquals(1, h.size());
 28          assertEquals("Tetanus", h.get(0).description());
 29      }
 30  
 31      @Test public void historyWithoutCategoryReturnsAllCategoriesOldestFirst() {
 32          List<MedicalEntry> h = record.getHistory(null, LocalDate.of(2020, 1, 1), LocalDate.of(2026, 12, 1));
 33          assertEquals(3, h.size());
 34          assertEquals("Flu", h.get(0).description());
 35      }
 36  
 37      @Test public void intervalBoundsAreInclusive() {
 38          assertEquals(1, record.getHistory(null, LocalDate.of(2025, 6, 2), LocalDate.of(2025, 6, 2)).size());
 39      }
 40  
 41      @Test public void historyIsGroupedByCategory() {
 42          Map<String, List<MedicalEntry>> g = record.groupedByCategory(LocalDate.of(2020, 1, 1), LocalDate.of(2026, 12,
        | 1));
 43          assertEquals(2, g.size());
 44          assertEquals(2, g.get("Vaccination").size());
 45      }
 46  
 47      @Test public void allergiesAreNormalisedAndCaseInsensitive() {
 48          assertTrue(record.isAllergicTo("PENICILLIN"));
 49          assertFalse(record.isAllergicTo("ibuprofen"));
 50      }
 51  
 52      @Test public void allergySetCannotBeModifiedFromOutside() {
 53          assertThrows(UnsupportedOperationException.class, () -> record.getAllergies().add("latex"));
 54      }
 55  }

lhm/tests/NotificationBridgeTest.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.BeforeEach;
  4  import lhm.minitest.Test;
  5  import lhm.model.*;
  6  import lhm.notification.*;
  7  
  8  import java.util.ArrayList;
  9  import java.util.List;
 10  
 11  import static lhm.minitest.Assert.*;
 12  
 13  /** Tests of the Bridge pattern: notification types (abstraction) are independent of the channels (implementor). */
 14  public class NotificationBridgeTest {
 15      private Fixture f;
 16      private EmailChannel email;
 17      private SmsChannel sms;
 18      private PatientPortalChannel portal;
 19  
 20      @BeforeEach public void setUp() {
 21          f = new Fixture();
 22          email = new EmailChannel("smtp.test");
 23          sms = new SmsChannel("sms.test");
 24          portal = new PatientPortalChannel("portal.test");
 25      }
 26  
 27      private Appointment appointment() { return f.sys.requestAppointment(f.seed.ben().getClientId(), Mode.WALK_IN); }
 28  
 29      @Test public void appointmentNotificationUsesTheEmailChannel() {
 30          assertTrue(new AppointmentNotification(email, "ben@x", appointment()).send("See you"));
 31          assertTrue(email.getOutbox().get(0).startsWith("EMAIL via smtp.test to ben@x"));
 32      }
 33  
 34      @Test public void smsHasNoSubjectLine() {
 35          new AppointmentNotification(sms, "0770", appointment()).send("Reminder");
 36          assertFalse(sms.getOutbox().get(0).contains("Appointment A-"));
 37          assertTrue(sms.getOutbox().get(0).contains("Reminder"));
 38      }
 39  
 40      @Test public void treatmentUpdateIsDeliveredToThePortal() {
 41          TreatmentCourse c = f.plannedCourse(f.seed.ben());
 42          new TreatmentUpdateNotification(portal, "ben", c).send("Estimate ready");
 43          assertTrue(portal.getOutbox().get(0).contains("[PLANNED] Estimate ready"));
 44          assertTrue(portal.getOutbox().get(0).contains("Treatment course " + c.getCourseId()));
 45      }
 46  
 47      @Test public void prescriptionNotificationMentionsTheSubstance() {
 48          Prescription p = new Prescription("RX-5", "Ibuprofen", "ibuprofen", Money.of("5.00"));
 49          new PrescriptionNotification(email, "ben@x", p).send("Ready");
 50          assertTrue(email.getOutbox().get(0).contains("[ibuprofen, collect at any surgery] Ready"));
 51      }
 52  
 53      @Test public void theSameNotificationCanSwitchChannel() {
 54          Notification n = new AppointmentNotification(email, "ben", appointment());
 55          n.send("first");
 56          n.setChannel(sms);
 57          n.send("second");
 58          assertEquals(1, email.getOutbox().size());
 59          assertEquals(1, sms.getOutbox().size());
 60          assertEquals("SMS", n.getChannelName());
 61      }
 62  
 63      @Test public void aNewChannelNeedsNoChangeToAnyNotificationClass() {
 64          List<String> sent = new ArrayList<>();
 65          NotificationChannel pager = new NotificationChannel() {       // a brand new channel, defined in the test
 66              public boolean deliver(String r, String s, String b) { return sent.add("PAGER " + r + " " + b); }
 67              public String name() { return "PAGER"; }
 68              public List<String> getOutbox() { return sent; }
 69          };
 70          new PrescriptionNotification(pager, "dr", new Prescription("RX-6", "x", "y", Money.of("1.00"))).send("call");
 71          assertEquals(1, sent.size());
 72      }
 73  
 74      @Test public void blankRecipientIsNotDelivered() {
 75          Notification n = new AppointmentNotification(email, " ", appointment());
 76          assertFalse(n.send("hello"));
 77          assertEquals(0, email.getOutbox().size());
 78      }
 79  
 80      @Test public void sentTimeIsRecordedOnlyWhenDelivered() {
 81          Notification n = new AppointmentNotification(email, "ben", appointment());
 82          assertTrue(n.getSentAt() == null);
 83          n.send("hi");
 84          assertNotNull(n.getSentAt());
 85      }
 86  
 87      @Test public void startingACourseNotifiesTheClientAndEveryPractitioner() {
 88          TreatmentCourse c = f.estimatedAmeliaCourse();
 89          f.sys.agreeEstimate(c.getCourseId(), true);
 90          long started = f.sys.getNotificationsFor(c.getCourseId()).stream().filter(n -> n.getMessage().equals("Treatment
        | course started")).count();
 91          assertEquals(2L, started);   // client (portal) + one practitioner (e-mail)
 92      }
 93  
 94      @Test public void onlineAppointmentUsesThePortalAndWalkInUsesSms() {
 95          NotificationChannel portalCh = f.sys.channel(ChannelType.PORTAL);
 96          NotificationChannel smsCh = f.sys.channel(ChannelType.SMS);
 97          f.sys.requestAppointment(f.seed.ben().getClientId(), Mode.ONLINE);
 98          f.sys.requestAppointment(f.seed.ben().getClientId(), Mode.WALK_IN);
 99          assertEquals(1, portalCh.getOutbox().size());
100          assertEquals(1, smsCh.getOutbox().size());
101      }
102  
103      @Test public void systemUsesAChannelThatWasRegisteredAtRunTime() {
104          TreatmentCourse c = f.plannedCourse(f.seed.ben());
105          EmailChannel replacement = new EmailChannel("smtp.backup");
106          f.sys.registerChannel(ChannelType.EMAIL, replacement);
107          f.sys.sendNotification(c.getCourseId(), "ben@x", "Hello");
108          assertEquals(1, replacement.getOutbox().size());
109      }
110  }

lhm/tests/OclConstraintTest.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.BeforeEach;
  4  import lhm.minitest.Test;
  5  import lhm.model.*;
  6  import lhm.ocl.Ocl;
  7  
  8  import java.math.BigDecimal;
  9  import java.time.LocalDate;
 10  import java.util.List;
 11  
 12  import static lhm.minitest.Assert.*;
 13  
 14  /**
 15   * One test per reachable OCL constraint: the test breaks the constraint on purpose and checks that exactly
 16   * that constraint id is reported. Invariants that the API already prevents are tested with fault injection.
 17   */
 18  public class OclConstraintTest {
 19      private Fixture f;
 20  
 21      @BeforeEach public void setUp() { f = new Fixture(); }
 22  
 23      private TreatmentCourse blank() { return f.sys.startTreatmentCourse(f.seed.ben().getClientId(), Fixture.END); }
 24  
 25      // ------------------------------------------------------------ invariants
 26      @Test public void I_INV1_baseCostMustNotBeNegative() {
 27          assertOcl("I_INV1", () -> new Operation("x", Money.of("-1.00"), Money.ZERO));
 28      }
 29      @Test public void I_INV2_externalChargeMustNotBeNegative() {
 30          assertOcl("I_INV2", () -> Fixture.knee().setExternalProviderCharge(Money.of("-5.00")));
 31      }
 32      @Test public void M_INV1_medicineQuantityAtLeastOne() {
 33          assertOcl("M_INV1", () -> new Medicine("x", Money.of("1.00"), 0, "x"));
 34      }
 35      @Test public void P_INV1_coverPercentageBetween0And100() {
 36          assertOcl("P_INV1", () -> new InsurancePolicy("P", "I", new BigDecimal("120"), Fixture.END));
 37      }
 38      @Test public void V_INV1_invoiceAmountsNotNegative() {
 39          assertOcl("V_INV1", () -> new Invoice("I", Money.of("-1.00"), Money.ZERO, Money.ZERO));
 40      }
 41      @Test public void V_INV2_insurerShareCannotExceedTotal() {
 42          assertOcl("V_INV2", () -> new Invoice("I", Money.of("10.00"), Money.ZERO, Money.of("11.00")));
 43      }
 44      @Test public void CL_INV1_clientNameNotBlank() {
 45          assertOcl("CL_INV1", () -> new Client("C-9", "  ", "x"));
 46      }
 47      @Test public void C_INV1_endDateMustBeAfterStartDate() {
 48          assertOcl("C_INV1", () -> f.sys.startTreatmentCourse(f.seed.ben().getClientId(), Fixture.TODAY));
 49      }
 50      @Test public void C_INV2_runningCourseNeedsAPractitioner() {
 51          TreatmentCourse c = blank();
 52          Fixture.force(c, "status", CourseStatus.ACTIVE);
 53          assertOcl("C_INV2", c::verifyInvariants);
 54      }
 55      @Test public void C_INV3_agreedEstimateNeedsAnInvoice() {
 56          TreatmentCourse c = blank();
 57          Fixture.force(c, "estimateAgreed", true);
 58          assertOcl("C_INV3", c::verifyInvariants);
 59      }
 60      @Test public void C_INV4_completedCourseNeedsFinalCostAndDate() {
 61          TreatmentCourse c = f.plannedCourse(f.seed.ben());
 62          Fixture.force(c, "status", CourseStatus.COMPLETED);
 63          assertOcl("C_INV4", c::verifyInvariants);
 64      }
 65      @Test public void C_INV5_operationNeedsASurgeon() {
 66          TreatmentCourse c = blank();
 67          f.sys.allocatePractitioner(c.getCourseId(), f.seed.drLee().getPractitionerId());
 68          f.sys.addService(c.getCourseId(), Fixture.knee());
 69          Fixture.force(c, "status", CourseStatus.ACTIVE);
 70          assertOcl("C_INV5", c::verifyInvariants);
 71      }
 72      @Test public void C_INV6_practitionerOnlyOnce() {
 73          TreatmentCourse c = f.plannedCourse(f.seed.ben());
 74          List<Practitioner> list = Fixture.get(c, "practitioners");
 75          list.add(f.seed.drHassan());
 76          assertOcl("C_INV6", c::verifyInvariants);
 77      }
 78  
 79      // ----------------------------------------------- TreatmentCourse operations
 80      @Test public void C_ALLOC_PRE1_noAllocationOnACancelledCourse() {
 81          TreatmentCourse c = blank();
 82          c.cancel();
 83          assertOcl("C_ALLOC_PRE1", () -> c.allocatePractitioner(f.seed.drLee()));
 84      }
 85      @Test public void C_ALLOC_PRE2_practitionerMustBeAvailable() {
 86          f.seed.drOkafor().markUnavailable(Fixture.TODAY);
 87          TreatmentCourse c = blank();
 88          assertOcl("C_ALLOC_PRE2", () -> f.sys.allocatePractitioner(c.getCourseId(), "P-002"));
 89      }
 90      @Test public void C_ALLOC_PRE3_samePractitionerTwice() {
 91          TreatmentCourse c = f.plannedCourse(f.seed.ben());
 92          assertOcl("C_ALLOC_PRE3", () -> f.sys.allocatePractitioner(c.getCourseId(), "P-001"));
 93      }
 94      @Test public void C_ADD_PRE1_noNewServicesOnceTheCourseIsActive() {
 95          TreatmentCourse c = f.activeAmeliaCourse();
 96          assertOcl("C_ADD_PRE1", () -> c.addService(Fixture.consult()));
 97      }
 98      @Test public void C_ADD_PRE2_sameItemTwice() {
 99          TreatmentCourse c = f.plannedCourse(f.seed.ben());
100          TreatmentItem item = Fixture.consult();
101          c.addService(item);
102          assertOcl("C_ADD_PRE2", () -> c.addService(item));
103      }
104      @Test public void C_EST_PRE1_onlyPlannedCoursesAreEstimated() {
105          TreatmentCourse c = f.activeAmeliaCourse();
106          assertOcl("C_EST_PRE1", c::estimateCost);
107      }
108      @Test public void C_EST_PRE2_estimateNeedsAContactPractitioner() {
109          TreatmentCourse c = blank();
110          c.addService(Fixture.consult());
111          assertOcl("C_EST_PRE2", c::estimateCost);
112      }
113      @Test public void C_EST_PRE3_estimateNeedsAtLeastOneService() {
114          TreatmentCourse c = f.plannedCourse(f.seed.ben());
115          assertOcl("C_EST_PRE3", c::estimateCost);
116      }
117      @Test public void C_CONF_PRE1_cannotAgreeWithoutAnEstimate() {
118          TreatmentCourse c = f.plannedCourse(f.seed.ben());
119          assertOcl("C_CONF_PRE1", c::confirmEstimate);
120      }
121      @Test public void C_CONF_PRE2_operationNeedsASurgeon() {
122          TreatmentCourse c = blank();
123          f.sys.allocatePractitioner(c.getCourseId(), f.seed.drLee().getPractitionerId());
124          f.sys.addService(c.getCourseId(), Fixture.knee());
125          f.sys.estimateCost(c.getCourseId());
126          assertOcl("C_CONF_PRE2", () -> f.sys.agreeEstimate(c.getCourseId(), true));
127          assertEquals(CourseStatus.PLANNED, c.getStatus());       // the failed call changed nothing
128      }
129      @Test public void C_DUR_PRE1_noDurationChangeOnACancelledCourse() {
130          TreatmentCourse c = f.activeAmeliaCourse();
131          c.cancel();
132          assertOcl("C_DUR_PRE1", () -> c.changeDuration(LocalDate.of(2027, 6, 1)));
133      }
134      @Test public void C_DUR_PRE2_newEndMustBeAfterStart() {
135          TreatmentCourse c = f.activeAmeliaCourse();
136          assertOcl("C_DUR_PRE2", () -> c.changeDuration(Fixture.TODAY));
137      }
138      @Test public void C_CAN_PRE1_cannotCancelTwice() {
139          TreatmentCourse c = blank();
140          c.cancel();
141          assertOcl("C_CAN_PRE1", c::cancel);
142      }
143      @Test public void C_RST_PRE1_activeCourseCannotBeRestarted() {
144          TreatmentCourse c = f.activeAmeliaCourse();
145          assertOcl("C_RST_PRE1", c::restart);
146      }
147      @Test public void C_RST_PRE1_neverAgreedCourseCannotBeRestarted() {
148          TreatmentCourse c = f.estimatedAmeliaCourse();
149          f.sys.agreeEstimate(c.getCourseId(), false);
150          assertOcl("C_RST_PRE1", c::restart);
151      }
152      @Test public void C_COM_PRE1_onlyActiveCoursesCanBeCompleted() {
153          TreatmentCourse c = f.plannedCourse(f.seed.ben());
154          assertOcl("C_COM_PRE1", () -> c.complete(Money.of("10.00"), Fixture.END));
155      }
156      @Test public void C_COM_PRE2_finalCostNotNegative() {
157          TreatmentCourse c = f.activeAmeliaCourse();
158          assertOcl("C_COM_PRE2", () -> c.complete(Money.of("-1.00"), Fixture.END));
159      }
160      @Test public void C_COM_PRE3_completionNotBeforeStart() {
161          TreatmentCourse c = f.activeAmeliaCourse();
162          assertOcl("C_COM_PRE3", () -> c.complete(Money.of("10.00"), LocalDate.of(2026, 11, 30)));
163      }
164      @Test public void C_RX_PRE1_prescriptionOnlyOnAnActiveCourse() {
165          TreatmentCourse c = f.plannedCourse(f.seed.ben());
166          assertOcl("C_RX_PRE1", () -> c.attachPrescription(new Prescription("RX", "x", "x", Money.of("1.00"))));
167      }
168      @Test public void C_RX_PRE2_noPrescriptionForAnAllergy() {
169          TreatmentCourse c = f.activeAmeliaCourse();
170          assertOcl("C_RX_PRE2", () -> c.attachPrescription(new Prescription("RX", "x", "PENICILLIN",
       | Money.of("1.00"))));
171      }
172  
173      // ------------------------------------------- prescription, appointment, record
174      @Test public void RX_SUS_PRE1_suspendTwice() {
175          Prescription p = new Prescription("RX", "x", "x", Money.of("1.00"));
176          p.suspend();
177          assertOcl("RX_SUS_PRE1", p::suspend);
178      }
179      @Test public void RX_CAN_PRE1_cancelTwice() {
180          Prescription p = new Prescription("RX", "x", "x", Money.of("1.00"));
181          p.cancel();
182          assertOcl("RX_CAN_PRE1", p::cancel);
183      }
184      @Test public void RX_GEN_PRE1_suspendedPrescriptionIsNotRepeated() {
185          RepeatPrescription rp = new RepeatPrescription("RX", "x", "x", Money.of("1.00"), Fixture.TODAY, 7);
186          rp.suspend();
187          assertOcl("RX_GEN_PRE1", rp::generateNext);
188      }
189      @Test public void RX_GEN_POST1_nextDueMustBeLater() {
190          RepeatPrescription rp = new RepeatPrescription("RX", "x", "x", Money.of("1.00"), Fixture.TODAY, 0);
191          assertOcl("RX_GEN_POST1", rp::generateNext);
192      }
193      @Test public void A_CONF_PRE1_confirmTwice() {
194          Appointment a = f.sys.requestAppointment(f.seed.ben().getClientId(), Mode.WALK_IN);
195          a.confirm();
196          assertOcl("A_CONF_PRE1", a::confirm);
197      }
198      @Test public void MR_HIST_PRE1_fromMustNotBeAfterTo() {
199          MedicalRecord r = f.seed.amelia().getMedicalRecord();
200          assertOcl("MR_HIST_PRE1", () -> r.getHistory(null, Fixture.TODAY, Fixture.TODAY.minusDays(1)));
201      }
202  
203      // ------------------------------------------------------------ TreatmentSystem
204      @Test public void S_REG_PRE1_clientNameRequired() {
205          assertOcl("S_REG_PRE1", () -> f.sys.registerClient("", "x"));
206      }
207      @Test public void S_CLIENT_PRE1_unknownClient() {
208          assertOcl("S_CLIENT_PRE1", () -> f.sys.requestAppointment("C-999", Mode.ONLINE));
209      }
210      @Test public void S_COURSE_PRE1_unknownCourse() {
211          assertOcl("S_COURSE_PRE1", () -> f.sys.estimateCost("TC-9999"));
212      }
213      @Test public void S_PRACT_PRE1_unknownPractitioner() {
214          TreatmentCourse c = blank();
215          assertOcl("S_PRACT_PRE1", () -> f.sys.allocatePractitioner(c.getCourseId(), "P-999"));
216      }
217      @Test public void S_APPT_PRE1_unknownAppointment() {
218          assertOcl("S_APPT_PRE1", () -> f.sys.confirmAppointment("A-999"));
219      }
220      @Test public void S_COVER_PRE1_coverNeedsAnEstimate() {
221          TreatmentCourse c = f.plannedCourse(f.seed.ben());
222          assertOcl("S_COVER_PRE1", () -> f.sys.calculateInsuranceCover(c.getCourseId()));
223      }
224      @Test public void S_RX_PRE1_noRepeatPrescriptionToGenerate() {
225          TreatmentCourse c = f.activeAmeliaCourse();
226          assertOcl("S_RX_PRE1", () -> f.sys.generateRepeatPrescription(c.getCourseId()));
227      }
228      @Test public void S_RX_PRE2_unknownPrescription() {
229          TreatmentCourse c = f.activeAmeliaCourse();
230          assertOcl("S_RX_PRE2", () -> f.sys.suspendPrescription(c.getCourseId(), "RX-404"));
231      }
232  
233      // -------------------------------------------------------- the checker itself
234      @Test public void checksCanBeSwitchedOffAndBackOn() {
235          try {
236              Ocl.setEnabled(false);
237              new Medicine("x", Money.of("1.00"), 0, "x");          // would violate M_INV1, but checks are off
238              assertFalse(Ocl.isEnabled());
239          } finally {
240              Ocl.setEnabled(true);
241          }
242          assertOcl("M_INV1", () -> new Medicine("x", Money.of("1.00"), 0, "x"));
243      }
244      @Test public void violationMessageNamesKindAndConstraint() {
245          var v = assertOcl("S_REG_PRE1", () -> f.sys.registerClient(" ", "x"));
246          assertEquals(lhm.ocl.OclViolation.Kind.PRECONDITION, v.getKind());
247          assertTrue(v.getMessage().contains("PRECONDITION S_REG_PRE1"));
248      }
249  }

lhm/tests/PrescriptionTest.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.BeforeEach;
  4  import lhm.minitest.Test;
  5  import lhm.model.*;
  6  
  7  import java.time.LocalDate;
  8  
  9  import static lhm.minitest.Assert.*;
 10  
 11  public class PrescriptionTest {
 12      private Fixture f;
 13      private TreatmentCourse course;
 14  
 15      @BeforeEach public void setUp() {
 16          f = new Fixture();
 17          course = f.activeAmeliaCourse();
 18      }
 19  
 20      private void issueRepeat() {
 21          f.sys.issuePrescription(course.getCourseId(),
 22                  new RepeatPrescription("RX-1", "Ibuprofen repeat", "ibuprofen", Money.of("5.00"), LocalDate.of(2026,
        | 12, 15), 14));
 23      }
 24  
 25      @Test public void prescriptionIsAttachedToTheCourse() {
 26          issueRepeat();
 27          assertEquals(1, course.getPrescriptions().size());
 28      }
 29  
 30      @Test public void repeatPrescriptionIsGeneratedAutomatically() {
 31          issueRepeat();
 32          Prescription next = f.sys.generateRepeatPrescription(course.getCourseId());
 33          assertEquals("RX-1/1", next.getPrescriptionId());
 34          assertTrue(next.isCollectable());
 35          assertEquals(2, course.getPrescriptions().size());
 36      }
 37  
 38      @Test public void repeatsFormASeries() {
 39          issueRepeat();
 40          f.sys.generateRepeatPrescription(course.getCourseId());
 41          assertEquals("RX-1/2", f.sys.generateRepeatPrescription(course.getCourseId()).getPrescriptionId());
 42      }
 43  
 44      @Test public void suspendedPrescriptionCannotBeCollected() {
 45          issueRepeat();
 46          f.sys.suspendPrescription(course.getCourseId(), "RX-1");
 47          assertFalse(course.getPrescriptions().get(0).isCollectable());
 48          assertEquals(PrescriptionStatus.SUSPENDED, course.getPrescriptions().get(0).getStatus());
 49      }
 50  
 51      @Test public void practitionerCanCancelAtAnyTime() {
 52          issueRepeat();
 53          f.sys.cancelPrescription(course.getCourseId(), "RX-1");
 54          assertEquals(PrescriptionStatus.CANCELLED, course.getPrescriptions().get(0).getStatus());
 55      }
 56  
 57      @Test public void suspendedPrescriptionCanStillBeCancelled() {
 58          issueRepeat();
 59          f.sys.suspendPrescription(course.getCourseId(), "RX-1");
 60          f.sys.cancelPrescription(course.getCourseId(), "RX-1");
 61          assertEquals(PrescriptionStatus.CANCELLED, course.getPrescriptions().get(0).getStatus());
 62      }
 63  
 64      @Test public void cancelledRepeatIsNotRepeatedAgain() {
 65          issueRepeat();
 66          f.sys.cancelPrescription(course.getCourseId(), "RX-1");
 67          assertOcl("S_RX_PRE1", () -> f.sys.generateRepeatPrescription(course.getCourseId()));
 68      }
 69  
 70      @Test public void allergicClientDoesNotGetThePrescription() {   // risk R4 of Assignment 1
 71          assertOcl("C_RX_PRE2", () -> f.sys.issuePrescription(course.getCourseId(),
 72                  new Prescription("RX-2", "Penicillin V", "Penicillin", Money.of("5.00"))));
 73          assertEquals(0, course.getPrescriptions().size());
 74      }
 75  
 76      @Test public void prescriptionNotificationGoesToTheClientPortal() {
 77          issueRepeat();
 78          long portalMessages = f.sys.getSentNotifications().stream()
 79                  .filter(n -> n.getChannelName().equals("PORTAL") && n.getMessage().equals("Prescription
        | issued")).count();
 80          assertEquals(1L, portalMessages);
 81      }
 82  }

lhm/tests/TreatmentCourseTest.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.BeforeEach;
  4  import lhm.minitest.Test;
  5  import lhm.model.*;
  6  
  7  import java.time.LocalDate;
  8  
  9  import static lhm.minitest.Assert.*;
 10  
 11  /** Life-cycle tests of the use case (PLANNED -> ACTIVE -> COMPLETED / CANCELLED -> ACTIVE). */
 12  public class TreatmentCourseTest {
 13      private Fixture f;
 14  
 15      @BeforeEach public void setUp() { f = new Fixture(); }
 16  
 17      @Test public void newCourseIsPlannedAndLinkedToTheClient() {
 18          TreatmentCourse c = f.sys.startTreatmentCourse(f.seed.ben().getClientId(), Fixture.END);
 19          assertEquals(CourseStatus.PLANNED, c.getStatus());
 20          assertEquals(Fixture.TODAY, c.getStartDate());
 21          assertEquals(1, f.seed.ben().getCourses().size());
 22      }
 23  
 24      @Test public void contactPractitionerIsTheFirstOneAllocated() {
 25          TreatmentCourse c = f.plannedCourse(f.seed.ben());
 26          f.sys.allocatePractitioner(c.getCourseId(), f.seed.drLee().getPractitionerId());
 27          assertEquals("Dr Amira Hassan", c.getContactPractitioner().getName());
 28          assertEquals(2, c.getPractitioners().size());
 29      }
 30  
 31      @Test public void treatmentMayInvolveManySurgeonsAndConsultants() {
 32          TreatmentCourse c = f.plannedCourse(f.seed.ben());
 33          f.sys.allocatePractitioner(c.getCourseId(), f.seed.drOkafor().getPractitionerId());
 34          f.sys.allocatePractitioner(c.getCourseId(), f.seed.drLee().getPractitionerId());
 35          assertEquals(3, c.getPractitioners().size());
 36      }
 37  
 38      @Test public void agreedEstimateStartsTheCourseAndCreatesAnInvoice() {
 39          TreatmentCourse c = f.estimatedAmeliaCourse();
 40          assertTrue(f.sys.agreeEstimate(c.getCourseId(), true));
 41          assertEquals(CourseStatus.ACTIVE, c.getStatus());
 42          assertTrue(c.isEstimateAgreed());
 43          assertEquals(1, c.getInvoices().size());
 44          assertEquals(InvoiceStatus.ISSUED, c.getInvoices().get(0).getStatus());
 45      }
 46  
 47      @Test public void declinedEstimateCancelsTheCourse() {
 48          TreatmentCourse c = f.estimatedAmeliaCourse();
 49          assertFalse(f.sys.agreeEstimate(c.getCourseId(), false));
 50          assertEquals(CourseStatus.CANCELLED, c.getStatus());
 51          assertEquals(0, c.getInvoices().size());
 52      }
 53  
 54      @Test public void cancellingAnActiveCourseVoidsItsInvoice() {
 55          TreatmentCourse c = f.activeAmeliaCourse();
 56          f.sys.cancelTreatment(c.getCourseId());
 57          assertEquals(CourseStatus.CANCELLED, c.getStatus());
 58          assertEquals(InvoiceStatus.VOID, c.getInvoices().get(0).getStatus());
 59      }
 60  
 61      @Test public void restartAddsTheExtraFeeAndAnInvoice() {
 62          TreatmentCourse c = f.activeAmeliaCourse();
 63          f.sys.cancelTreatment(c.getCourseId());
 64          Invoice fee = f.sys.restartTreatment(c.getCourseId());
 65          assertMoney("75.00", fee.calculateTotal());
 66          assertMoney("2987.60", c.getEstimatedCost());            // 2912.60 + 75.00
 67          assertEquals(CourseStatus.ACTIVE, c.getStatus());
 68          assertEquals(1, c.getRestartCount());
 69          assertEquals(2, c.getInvoices().size());
 70      }
 71  
 72      @Test public void durationCanBeChangedDuringTheTreatment() {
 73          TreatmentCourse c = f.activeAmeliaCourse();
 74          f.sys.changeDuration(c.getCourseId(), LocalDate.of(2027, 5, 1));
 75          assertEquals(LocalDate.of(2027, 5, 1), c.getPlannedEndDate());
 76      }
 77  
 78      @Test public void completionStoresFinalCostAndDate() {
 79          TreatmentCourse c = f.activeAmeliaCourse();
 80          f.sys.recordCompletion(c.getCourseId(), Money.of("2800.00"), LocalDate.of(2027, 2, 20));
 81          assertEquals(CourseStatus.COMPLETED, c.getStatus());
 82          assertMoney("2800.00", c.getFinalCost());
 83          assertEquals(LocalDate.of(2027, 2, 20), c.getCompletionDate());
 84      }
 85  
 86      @Test public void operationIsAcceptedWhenASurgeonIsOnTheCourse() {
 87          TreatmentCourse c = f.estimatedAmeliaCourse();
 88          assertTrue(c.getPractitioners().get(0) instanceof Surgeon);
 89          c.confirmEstimate();
 90          assertEquals(CourseStatus.ACTIVE, c.getStatus());
 91      }
 92  
 93      @Test public void courseExposesNoModifiableCollections() {
 94          TreatmentCourse c = f.estimatedAmeliaCourse();
 95          assertThrows(UnsupportedOperationException.class, () -> c.getItems().clear());
 96          assertThrows(UnsupportedOperationException.class, () -> c.getPractitioners().clear());
 97          assertThrows(UnsupportedOperationException.class, () -> c.getInvoices().clear());
 98      }
 99  }

lhm/tests/TreatmentSystemTest.java
  1  package lhm.tests;
  2  
  3  import lhm.minitest.BeforeEach;
  4  import lhm.minitest.Test;
  5  import lhm.model.*;
  6  
  7  import java.time.LocalDate;
  8  import java.util.List;
  9  
 10  import static lhm.minitest.Assert.*;
 11  
 12  /** Integration tests through the facade: the complete scenario of the use case. */
 13  public class TreatmentSystemTest {
 14      private Fixture f;
 15  
 16      @BeforeEach public void setUp() { f = new Fixture(); }
 17  
 18      @Test public void clientsGetSequentialIds() {
 19          Client a = f.sys.registerClient("New One", "n1@x");
 20          Client b = f.sys.registerClient("New Two", "n2@x");
 21          assertEquals("C-004", a.getClientId());      // three clients come from the seed data
 22          assertEquals("C-005", b.getClientId());
 23      }
 24  
 25      @Test public void unknownClientIsRegisteredWhenNotFound() {
 26          int before = f.sys.getClients().size();
 27          Client c = f.sys.findOrRegisterClient("Walk In", "walkin@x");
 28          assertEquals(before + 1, f.sys.getClients().size());
 29          assertEquals(c, f.sys.findOrRegisterClient("Walk In", "walkin@x"));    // found, not registered twice
 30          assertEquals(before + 1, f.sys.getClients().size());
 31      }
 32  
 33      @Test public void appointmentIsRecordedThenConfirmed() {
 34          Appointment a = f.sys.requestAppointment(f.seed.amelia().getClientId(), Mode.ONLINE);
 35          assertFalse(a.isConfirmed());
 36          f.sys.confirmAppointment(a.getAppointmentId());
 37          assertTrue(a.isConfirmed());
 38          assertEquals(1, f.seed.amelia().getAppointments().size());
 39          assertEquals(Fixture.TODAY.atTime(9, 0), a.getDateTime());
 40      }
 41  
 42      @Test public void printedHistoryIsGroupedAndShowsTheAllergyAlert() {
 43          String text = f.sys.printHistory(f.seed.amelia().getClientId(), LocalDate.of(2020, 1, 1), Fixture.TODAY);
 44          assertTrue(text.contains("Vaccination:"));
 45          assertTrue(text.contains("Operation:"));
 46          assertTrue(text.contains("ALLERGY ALERT: penicillin"));
 47      }
 48  
 49      @Test public void printedHistoryOfAClientWithoutEntriesSaysSo() {
 50          String text = f.sys.printHistory(f.seed.chloe().getClientId(), LocalDate.of(2020, 1, 1), Fixture.TODAY);
 51          assertTrue(text.contains("(no entries)"));
 52          assertFalse(text.contains("ALLERGY"));
 53      }
 54  
 55      @Test public void historyIsRetrievedFromTheClientsRecord() {
 56          assertEquals(f.seed.amelia().getMedicalRecord(), f.sys.retrieveMedicalHistory(f.seed.amelia().getClientId()));
 57      }
 58  
 59      @Test public void siteManagerCanListAllCoursesOfAllClients() {
 60          f.plannedCourse(f.seed.amelia());
 61          f.plannedCourse(f.seed.ben());
 62          List<TreatmentCourse> all = f.sys.listTreatmentCourses();
 63          assertEquals(2, all.size());
 64          assertEquals("TC-0001", all.get(0).getCourseId());
 65      }
 66  
 67      @Test public void listOfCoursesCannotBeUsedToChangeTheSystem() {
 68          f.plannedCourse(f.seed.amelia());
 69          assertThrows(UnsupportedOperationException.class, () -> f.sys.listTreatmentCourses().clear());
 70      }
 71  
 72      @Test public void completeMainFlowOfTheUseCase() {
 73          String amelia = f.seed.amelia().getClientId();
 74          Appointment a = f.sys.requestAppointment(amelia, Mode.ONLINE);             // 1
 75          f.sys.confirmAppointment(a.getAppointmentId());
 76          assertFalse(f.sys.retrieveMedicalHistory(amelia).getAllergies().isEmpty()); // 2-3
 77          TreatmentCourse c = f.sys.startTreatmentCourse(amelia, Fixture.END);        // 4
 78          f.sys.allocatePractitioner(c.getCourseId(), f.seed.drHassan().getPractitionerId());
 79          f.sys.addService(c.getCourseId(), Fixture.knee());
 80          assertMoney("2750.00", f.sys.estimateCost(c.getCourseId()));                 // 5: 2500 + 10% surcharge
 81          assertTrue(f.sys.agreeEstimate(c.getCourseId(), true));                      // 6-7
 82          f.sys.recordCompletion(c.getCourseId(), Money.of("2750.00"), LocalDate.of(2027, 1, 20)); // 8
 83          assertEquals(CourseStatus.COMPLETED, c.getStatus());
 84      }
 85  }


 Appendix C – Test output
ItemCostTest
  PASS  clinicalReportCostIsBaseCost
  PASS  consultationCostIsRateTimesHours
  PASS  externalProviderChargeIsAddedToAnyItem
  PASS  medicineCostIsUnitPriceTimesQuantity
  PASS  operationCostIsBasePlusTheatreFee
  PASS  polymorphicCallGivesDifferentCostsThroughTheBaseType
  PASS  practitionerAvailabilityCanBeBlocked
  PASS  practitionerRolesArePolymorphic
  PASS  prescriptionCostIsDispensingFee
  PASS  repeatPrescriptionGeneratesNextInSeries
  PASS  vaccinationCostIsBasePlusVariableFee
 
MedicalRecordTest
  PASS  allergiesAreNormalisedAndCaseInsensitive
  PASS  allergySetCannotBeModifiedFromOutside
  PASS  historyCanBeFilteredByCategoryAndInterval
  PASS  historyIsGroupedByCategory
  PASS  historyWithoutCategoryReturnsAllCategoriesOldestFirst
  PASS  intervalBoundsAreInclusive
 
TreatmentCourseTest
  PASS  agreedEstimateStartsTheCourseAndCreatesAnInvoice
  PASS  cancellingAnActiveCourseVoidsItsInvoice
  PASS  completionStoresFinalCostAndDate
  PASS  contactPractitionerIsTheFirstOneAllocated
  PASS  courseExposesNoModifiableCollections
  PASS  declinedEstimateCancelsTheCourse
  PASS  durationCanBeChangedDuringTheTreatment
  PASS  newCourseIsPlannedAndLinkedToTheClient
  PASS  operationIsAcceptedWhenASurgeonIsOnTheCourse
  PASS  restartAddsTheExtraFeeAndAnInvoice
  PASS  treatmentMayInvolveManySurgeonsAndConsultants
 
InsuranceTest
  PASS  coverOfACourseMatchesTheBreakdown
  PASS  expiredPolicyIsIgnored
  PASS  firstMatchingSurchargeRuleWins
  PASS  fullCoverLeavesNothingForTheClient
  PASS  insuredEstimateAddsSurchargesToOperationsAndMedicine
  PASS  insurerPaysItsPercentageOfTheBillIncludingSurcharges
  PASS  insurerShareAndClientShareAddUpToTheTotal
  PASS  invoiceCarriesTheInsurerAndClientShares
  PASS  itemWithoutARuleHasNoSurcharge
  PASS  policyValidityIncludesTheLastDay
  PASS  roundingUsesHalfUpToTwoDecimals
  PASS  selfFundedClientPaysEverything
 
PrescriptionTest
  PASS  allergicClientDoesNotGetThePrescription
  PASS  cancelledRepeatIsNotRepeatedAgain
  PASS  practitionerCanCancelAtAnyTime
  PASS  prescriptionIsAttachedToTheCourse
  PASS  prescriptionNotificationGoesToTheClientPortal
  PASS  repeatPrescriptionIsGeneratedAutomatically
  PASS  repeatsFormASeries
  PASS  suspendedPrescriptionCanStillBeCancelled
  PASS  suspendedPrescriptionCannotBeCollected
 
NotificationBridgeTest
  PASS  aNewChannelNeedsNoChangeToAnyNotificationClass
  PASS  appointmentNotificationUsesTheEmailChannel
  PASS  blankRecipientIsNotDelivered
  PASS  onlineAppointmentUsesThePortalAndWalkInUsesSms
  PASS  prescriptionNotificationMentionsTheSubstance
  PASS  sentTimeIsRecordedOnlyWhenDelivered
  PASS  smsHasNoSubjectLine
  PASS  startingACourseNotifiesTheClientAndEveryPractitioner
  PASS  systemUsesAChannelThatWasRegisteredAtRunTime
  PASS  theSameNotificationCanSwitchChannel
  PASS  treatmentUpdateIsDeliveredToThePortal
 
TreatmentSystemTest
  PASS  appointmentIsRecordedThenConfirmed
  PASS  clientsGetSequentialIds
  PASS  completeMainFlowOfTheUseCase
  PASS  historyIsRetrievedFromTheClientsRecord
  PASS  listOfCoursesCannotBeUsedToChangeTheSystem
  PASS  printedHistoryIsGroupedAndShowsTheAllergyAlert
  PASS  printedHistoryOfAClientWithoutEntriesSaysSo
  PASS  siteManagerCanListAllCoursesOfAllClients
  PASS  unknownClientIsRegisteredWhenNotFound
 
OclConstraintTest
  PASS  A_CONF_PRE1_confirmTwice
  PASS  CL_INV1_clientNameNotBlank
  PASS  C_ADD_PRE1_noNewServicesOnceTheCourseIsActive
  PASS  C_ADD_PRE2_sameItemTwice
  PASS  C_ALLOC_PRE1_noAllocationOnACancelledCourse
  PASS  C_ALLOC_PRE2_practitionerMustBeAvailable
  PASS  C_ALLOC_PRE3_samePractitionerTwice
  PASS  C_CAN_PRE1_cannotCancelTwice
  PASS  C_COM_PRE1_onlyActiveCoursesCanBeCompleted
  PASS  C_COM_PRE2_finalCostNotNegative
  PASS  C_COM_PRE3_completionNotBeforeStart
  PASS  C_CONF_PRE1_cannotAgreeWithoutAnEstimate
  PASS  C_CONF_PRE2_operationNeedsASurgeon
  PASS  C_DUR_PRE1_noDurationChangeOnACancelledCourse
  PASS  C_DUR_PRE2_newEndMustBeAfterStart
  PASS  C_EST_PRE1_onlyPlannedCoursesAreEstimated
  PASS  C_EST_PRE2_estimateNeedsAContactPractitioner
  PASS  C_EST_PRE3_estimateNeedsAtLeastOneService
  PASS  C_INV1_endDateMustBeAfterStartDate
  PASS  C_INV2_runningCourseNeedsAPractitioner
  PASS  C_INV3_agreedEstimateNeedsAnInvoice
  PASS  C_INV4_completedCourseNeedsFinalCostAndDate
  PASS  C_INV5_operationNeedsASurgeon
  PASS  C_INV6_practitionerOnlyOnce
  PASS  C_RST_PRE1_activeCourseCannotBeRestarted
  PASS  C_RST_PRE1_neverAgreedCourseCannotBeRestarted
  PASS  C_RX_PRE1_prescriptionOnlyOnAnActiveCourse
  PASS  C_RX_PRE2_noPrescriptionForAnAllergy
  PASS  I_INV1_baseCostMustNotBeNegative
  PASS  I_INV2_externalChargeMustNotBeNegative
  PASS  MR_HIST_PRE1_fromMustNotBeAfterTo
  PASS  M_INV1_medicineQuantityAtLeastOne
  PASS  P_INV1_coverPercentageBetween0And100
  PASS  RX_CAN_PRE1_cancelTwice
  PASS  RX_GEN_POST1_nextDueMustBeLater
  PASS  RX_GEN_PRE1_suspendedPrescriptionIsNotRepeated
  PASS  RX_SUS_PRE1_suspendTwice
  PASS  S_APPT_PRE1_unknownAppointment
  PASS  S_CLIENT_PRE1_unknownClient
  PASS  S_COURSE_PRE1_unknownCourse
  PASS  S_COVER_PRE1_coverNeedsAnEstimate
  PASS  S_PRACT_PRE1_unknownPractitioner
  PASS  S_REG_PRE1_clientNameRequired
  PASS  S_RX_PRE1_noRepeatPrescriptionToGenerate
  PASS  S_RX_PRE2_unknownPrescription
  PASS  V_INV1_invoiceAmountsNotNegative
  PASS  V_INV2_insurerShareCannotExceedTotal
  PASS  checksCanBeSwitchedOffAndBackOn
  PASS  violationMessageNamesKindAndConstraint
 
------------------------------------------------------------
Tests run: 118, passed: 118, failed: 0, time: 466 ms

