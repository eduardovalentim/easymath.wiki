# Welcome to the EasyMath wiki!

## What is EasyMath?

**EasyMath** is a Java compile time library based on [APT (Annotation Processing Tool)](http://docs.oracle.com/javase/7/docs/technotes/guides/apt/), [ANTLR (Another Tool For Language Recognition)](http://www.antlr.org) and [Apache Velocity](http://velocity.apache.org) created to parse a mathematical formula and generate the calculation necessary to process the inputs and return the result.

**_It was developed to help programmers to create mathematical functions in a fast paced and flexible way._**

## Examples

* Algebra

1) Define the @Formula you need in a abstract method:
 
```java
import java.math.BigDecimal;
import br.com.easymath.annotations.Formula;

public abstract class Algebra {

	@Formula("(a ^ 3) + (b ^ 3)")
	public abstract double cubesSum(Number... args);

	@Formula("(a + b) * ((a ^ 2) - (a * b) + (b ^ 2))")
	public abstract BigDecimal cubesSumExpansion(Number... args);
}
```

2) Compile the code (of course you'll need setup) and see an **automagically** implementation of the abstract class `Algebra`.

```java
import static br.com.easymath.Numbers.*;

import java.math.BigDecimal;
import java.math.MathContext;
import java.math.RoundingMode;

import javax.annotation.Generated;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import br.com.easymath.FunctionCatalog;
import br.com.easymath.functions.CoreFunctionCatalog;

@Generated("br.com.easymath.processor.mathematical.MathematicalProcessor")
@SuppressWarnings({ "all", "warnings", "unchecked", "unused", "cast" })
public class AlgebraMath extends Algebra {

	private static Logger logger = LoggerFactory.getLogger(AlgebraMath.class);

	private static final java.math.BigDecimal BD2 = new BigDecimal("2");
	private static final double D3 = 3D;

	private FunctionCatalog catalog = new CoreFunctionCatalog();

	/**
	 * Public constructor with catalog customization
	 * 
	 * @param catalogs
	 */
	public AlgebraMath(FunctionCatalog... catalogs) {
		/*
		 * Method protection
		 */
		if (catalogs == null)
			throw new IllegalArgumentException("Argument 'catalogs' cannot be null.");
		/*
		 * Join the default catalog with all informed
		 */
		this.catalog = catalog.join(catalogs);
	}

	/**
	 * Formula: cubesSum=(a ^ 3) + (b ^ 3)
	 */
	@Override
	public double cubesSum(Number... inputs) {
		/*
		 * Method protection block
		 */
		if (inputs == null)
			throw new IllegalArgumentException("Argument 'inputs' cannot be null.");
		if (inputs.length != 2)
			throw new IllegalArgumentException(
					"Length mismatch for argument 'inputs'. Expected '2' actual '" + inputs.length + "'");
		/*
		 * Typecast block
		 */
		double a = toDouble(inputs[0], 0);
		double b = toDouble(inputs[1], 1);

		return cubesSum(a, b);
	}

	/**
	 * Formula: cubesSum=(a ^ 3) + (b ^ 3)
	 */
	public double cubesSum(double a, double b) {
		logger.trace("Entering with arguments: {}", new Object[] { a, b });
		/*
		 * Function precision and rounding mode definition
		 */
		MathContext mc = new MathContext(7, RoundingMode.HALF_UP);
		/*
		 * Function resolution
		 */
		double r1 = toDouble(catalog.solve("pow", mc, a, D3), 0);
		double r2 = toDouble(catalog.solve("pow", mc, b, D3), 0);
		double r0 = r1 + r2;
		/*
		 * Result
		 */
		logger.trace("Exiting...");
		return r0;
	}

	/**
	 * Formula: cubesSumExpansion=(a + b) * ((a ^ 2) - (a * b) + (b ^ 2))
	 */
	@Override
	public java.math.BigDecimal cubesSumExpansion(Number... inputs) {
		/*
		 * Method protection block
		 */
		if (inputs == null)
			throw new IllegalArgumentException("Argument 'inputs' cannot be null.");
		if (inputs.length != 2)
			throw new IllegalArgumentException(
					"Length mismatch for argument 'inputs'. Expected '2' actual '" + inputs.length + "'");
		/*
		 * Typecast block
		 */
		java.math.BigDecimal a = toBigDecimal(inputs[0], 0);
		java.math.BigDecimal b = toBigDecimal(inputs[1], 1);

		return cubesSumExpansion(a, b);
	}

	/**
	 * Formula: cubesSumExpansion=(a + b) * ((a ^ 2) - (a * b) + (b ^ 2))
	 */
	public java.math.BigDecimal cubesSumExpansion(java.math.BigDecimal a, java.math.BigDecimal b) {
		logger.trace("Entering with arguments: {}", new Object[] { a, b });
		/*
		 * Method protection block
		 */
		if (a == null)
			throw new IllegalArgumentException("Argument 'a' cannot be null.");
		if (b == null)
			throw new IllegalArgumentException("Argument 'b' cannot be null.");
		/*
		 * Function precision and rounding mode definition
		 */
		MathContext mc = new MathContext(7, RoundingMode.HALF_UP);
		/*
		 * Function resolution
		 */
		java.math.BigDecimal r1 = a.add(b, mc);
		java.math.BigDecimal r4 = toBigDecimal(catalog.solve("pow", mc, a, BD2), 0);
		java.math.BigDecimal r5 = a.multiply(b, mc);
		java.math.BigDecimal r3 = r4.subtract(r5, mc);
		java.math.BigDecimal r6 = toBigDecimal(catalog.solve("pow", mc, b, BD2), 0);
		java.math.BigDecimal r2 = r3.add(r6, mc);
		java.math.BigDecimal r0 = r1.multiply(r2, mc);
		/*
		 * Result
		 */
		logger.trace("Exiting...");
		return r0;
	}
}
```

* Trigonometry

1) Define the @Formula you need in a abstract method:

```java
import java.math.BigDecimal;
import br.com.easymath.annotations.Formula;

public abstract class Trigonometry {

    /**
     * 
     * @param args
     * @return
     */
	@Formula("sin(alpha + beta)")
	public abstract BigDecimal sinAB(Number... args);

    /**
     * 
     * @param args
     * @return
     */
	@Formula("sin(alpha) * cos(beta) + sin(beta) * cos(alpha)")
	public abstract double sinABExpansion(Number... args);
}
```

2) Implements the `sin` and `cos` function

```java
import static br.com.easymath.Numbers.toDouble;
import java.math.MathContext;
import br.com.easymath.Function;

public class SinFunction implements Function<Number> {

	public static final SinFunction INSTANCE = new SinFunction();
	
	@Override
	public String name() {
		return "sin";
	}

	@Override
	public Number perform(MathContext mc, Number... inputs) {
		return Math.sin(toDouble(inputs[0], 0));
	}
}

///

import static br.com.easymath.Numbers.toDouble;
import java.math.MathContext;
import br.com.easymath.Function;

public class CosFunction implements Function<Number> {

	public static final CosFunction INSTANCE = new CosFunction();
	
	@Override
	public String name() {
		return "cos";
	}

	@Override
	public Number perform(MathContext mc, Number... inputs) {
		return Math.cos(toDouble(inputs[0], 0));
	}

}
```

3) Register the functions in a `FunctionCatalog`

```java
    FunctionCatalog catalog = FunctionCatalog.valueOf(
       SinFunction.INSTANCE, 
       CosFunction.INSTANCE
    );
```

4) Use your newly created class as you wish, just don`t forget the catalog.

```java
	@Test
	public void test() {
		TrigonometryMath trigonometry = new TrigonometryMath(catalog);
	
		BigDecimal actual = trigonometry.sinAB(45, 70);
		double expected = trigonometry.sinABExpansion(45d, 70d);
		
		Assert.assertEquals(expected, actual.doubleValue(), 0.001);
	}
```