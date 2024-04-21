MySQL sequence in a column using allocationSize attribute.
allocationSize - The value to increment by when allocating sequence numbers from the sequence.

ex - 
	@GeneratedValue(generator = "customer_seq") // Auto generated (DB => sequence)
	@SequenceGenerator(name = "customer_seq", sequenceName = "customer_seq", allocationSize = 1)
	@Id
	@Column(nullable = false, insertable = false, updatable = false)
	private long customer_code;
