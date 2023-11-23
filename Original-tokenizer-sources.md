# Original sources
Tokenizer classes decompiled from Jitterbit Studio's syntax highlighting (10.55).

## Tokens
`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\Tokens.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import org.jitterbit.util.text.partition.WordToken;
import org.jitterbit.util.text.partition.RegExToken;
import org.jitterbit.util.text.partition.BooleanConstant;
import org.jitterbit.util.text.partition.StringLiteralToken;
import org.jitterbit.util.text.partition.BlockCommentToken;
import org.jitterbit.util.text.partition.SingleLineCommentToken;
import org.jitterbit.util.text.partition.OneOfToken;
import org.jitterbit.util.text.partition.Token;

public final class Tokens
{
    public static final Token NO_CODE;
    public static final Token BEGIN_TRANS;
    public static final Token END_TRANS;
    public static final Token SINGLE_LINE_COMMENT;
    public static final Token BLOCK_COMMENT;
    public static final Token STRING;
    public static final Token RAISE_ERROR;
    public static final Token FUNCTION_JS;
    public static final Token FUNCTION_JB;
    public static final Token OPERATOR;
    public static final Token BOOLEAN;
    public static final Token GROUPING;
    public static final Token SOURCE_PATH;
    public static final Token GLOBAL_DATA_ELEMENT;
    public static final NonGlobalVariableToken PROJECT_VARIABLE;
    public static final NonGlobalVariableToken LOCAL_VARIABLE;
    public static final Token NUMERIC_CONSTANT;
    public static final Token WORD_TOKEN;
    
    private Tokens() {
    }
    
    static {
        NO_CODE = (Token)new NoCodeToken();
        BEGIN_TRANS = (Token)new OneOfToken(new String[] { "<trans>" }, false);
        END_TRANS = (Token)new OneOfToken(new String[] { "</trans>" }, false);
        SINGLE_LINE_COMMENT = (Token)new SingleLineCommentToken();
        BLOCK_COMMENT = (Token)new BlockCommentToken();
        STRING = (Token)new StringLiteralToken();
        RAISE_ERROR = (Token)new RaiseErrorToken();
        FUNCTION_JS = (Token)new FunctionToken(true);
        FUNCTION_JB = (Token)new FunctionToken(false);
        OPERATOR = (Token)new OperatorToken();
        BOOLEAN = (Token)new BooleanConstant();
        GROUPING = (Token)new GroupingToken();
        SOURCE_PATH = (Token)new SourcePathToken();
        GLOBAL_DATA_ELEMENT = (Token)new GlobalDataElementToken();
        PROJECT_VARIABLE = new NonGlobalVariableToken();
        LOCAL_VARIABLE = new NonGlobalVariableToken();
        NUMERIC_CONSTANT = (Token)new RegExToken("[-+]?[0-9]*\\.?[0-9]+([eE][-+]?[0-9]+)?\\b");
        WORD_TOKEN = (Token)new WordToken();
    }
}
```
## Token (interface)
`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\Token.java`

```java
package org.jitterbit.util.text.partition;

public interface Token
{
    String lexeme();
    
    int offset();
    
    boolean matches(final String p0, final int p1);
    
    boolean isWhitespace();
}
```

## NonGlobalVariableToken
`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\NonGlobalVariableToken.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import org.jitterbit.util.text.partition.Token;

public final class NonGlobalVariableToken implements Token
{
    private int offset;
    private String lexeme;
    
    public void replace(final Token globalDe) {
        this.offset = globalDe.offset();
        this.lexeme = globalDe.lexeme();
    }
    
    public String lexeme() {
        return this.lexeme;
    }
    
    public int offset() {
        return this.offset;
    }
    
    public boolean matches(final String input, final int offset) {
        throw new UnsupportedOperationException();
    }
    
    public boolean isWhitespace() {
        return false;
    }
}
```

## NoCodeToken
`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\NoCodeToken.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import org.jitterbit.util.text.partition.Token;

final class NoCodeToken implements Token
{
    private String lexeme;
    private int offset;
    
    public String lexeme() {
        return this.lexeme;
    }
    
    public boolean matches(final String input, final int offset) {
        final int end = input.toLowerCase().indexOf("<trans>", offset);
        if (end == -1 || end > offset) {
            this.offset = offset;
            this.lexeme = ((end >= 0) ? input.substring(offset, end) : input.substring(offset));
            return true;
        }
        this.offset = -1;
        this.lexeme = null;
        return false;
    }
    
    public int offset() {
        return this.offset;
    }
    
    public boolean isWhitespace() {
        return false;
    }
    
    @Override
    public String toString() {
        return this.lexeme + " @" + this.offset;
    }
}
```

## OneOfToken

`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\OneOfToken.java`

```java
package org.jitterbit.util.text.partition;

import com.google.common.collect.UnmodifiableIterator;
import java.util.Collection;
import com.google.common.collect.ImmutableList;

public class OneOfToken implements Token
{
    private final ImmutableList<String> values;
    private final boolean caseSensitive;
    private final boolean wholeWord;
    private String lexeme;
    private int offset;
    
    public OneOfToken(final String[] values, final boolean caseSensitive) {
        this(values, caseSensitive, false);
    }
    
    public OneOfToken(final String[] values, final boolean caseSensitive, final boolean wholeWord) {
        this((Collection<String>)ImmutableList.copyOf((Object[])values), caseSensitive, wholeWord);
    }
    
    public OneOfToken(final Collection<String> values, final boolean caseSensitive) {
        this(values, caseSensitive, false);
    }
    
    public OneOfToken(final Collection<String> values, final boolean caseSensitive, final boolean wholeWord) {
        this.offset = -1;
        this.values = (ImmutableList<String>)ImmutableList.copyOf((Collection)values);
        this.caseSensitive = caseSensitive;
        this.wholeWord = wholeWord;
    }
    
    @Override
    public String lexeme() {
        return this.lexeme;
    }
    
    @Override
    public final int offset() {
        return this.offset;
    }
    
    @Override
    public final boolean isWhitespace() {
        return false;
    }
    
    @Override
    public final boolean matches(final String input, final int offset) {
        for (final String value : this.values) {
            if (input.length() - offset < value.length()) {
                continue;
            }
            final String part = input.substring(offset, offset + value.length());
            final boolean matches = this.caseSensitive ? part.equals(value) : part.equalsIgnoreCase(value);
            if (!matches) {
                continue;
            }
            if (this.wholeWord && !this.checkWordBoundary(input, offset, value)) {
                continue;
            }
            this.lexeme = value;
            this.offset = offset;
            return true;
        }
        this.lexeme = null;
        this.offset = -1;
        return false;
    }
    
    private boolean checkWordBoundary(final String input, final int offset, final String value) {
        final int end = offset + value.length();
        if (end == input.length()) {
            return true;
        }
        final char c = input.charAt(end);
        return !Character.isJavaIdentifierStart(c) && !Character.isJavaIdentifierPart(c);
    }
    
    @Override
    public final String toString() {
        return this.lexeme() + " @" + this.offset();
    }
}
```

## SingleLineCommentToken

`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\SingleLineCommentToken.java`

```java
package org.jitterbit.util.text.partition;

public class SingleLineCommentToken extends StartEndBoundaryToken
{
    public SingleLineCommentToken() {
        super("//", "\n");
    }
}
```

## StartEndBoundaryToken

`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\StartEndBoundaryToken.java`

```java
package org.jitterbit.util.text.partition;

public class StartEndBoundaryToken implements Token
{
    private final String startDelim;
    private final int startLength;
    private final String endDelim;
    private final int endLength;
    private String lexeme;
    private int offset;
    
    public StartEndBoundaryToken(final String start, final String end) {
        this.startDelim = start;
        this.startLength = start.length();
        this.endDelim = end;
        this.endLength = end.length();
    }
    
    @Override
    public String lexeme() {
        return this.lexeme;
    }
    
    @Override
    public int offset() {
        return this.offset;
    }
    
    @Override
    public boolean isWhitespace() {
        return false;
    }
    
    @Override
    public boolean matches(final String input, final int offset) {
        if (input.length() - offset >= this.startLength && input.substring(offset, offset + this.startLength).equals(this.startDelim)) {
            this.lexeme = this.extractLexeme(input, offset + this.startLength);
            this.offset = offset;
            return true;
        }
        this.lexeme = null;
        this.offset = -1;
        return false;
    }
    
    private String extractLexeme(final String input, final int start) {
        final int end = input.indexOf(this.endDelim, start);
        if (end == -1) {
            return input.substring(start - this.startLength);
        }
        return input.substring(start - this.startLength, end + this.endLength);
    }
    
    @Override
    public String toString() {
        return this.lexeme() + " @" + this.offset();
    }
}
```

## BlockCommentToken

`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\BlockCommentToken.java`

```java
package org.jitterbit.util.text.partition;

public class BlockCommentToken extends StartEndBoundaryToken
{
    public BlockCommentToken() {
        super("/*", "*/");
    }
}
```

## StringLiteralToken

`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\StringLiteralToken.java`

```java
package org.jitterbit.util.text.partition;

public class StringLiteralToken implements Token
{
    private String lexeme;
    private int offset;
    
    @Override
    public String lexeme() {
        return this.lexeme;
    }
    
    @Override
    public int offset() {
        return this.offset;
    }
    
    @Override
    public boolean isWhitespace() {
        return false;
    }
    
    @Override
    public boolean matches(final String input, final int offset) {
        final char c = input.charAt(offset);
        if (c == '\"' || c == '\'') {
            this.lexeme = this.extractLexeme(input, offset + 1, c);
            this.offset = offset;
            return true;
        }
        return false;
    }
    
    private String extractLexeme(final String input, final int start, final char qualifier) {
        boolean escaped = false;
        for (int n = start, len = input.length(); n < len; ++n) {
            final char c = input.charAt(n);
            if (c == qualifier) {
                if (!escaped) {
                    return input.substring(start - 1, n + 1);
                }
                escaped = false;
            }
            else {
                escaped = (c == '\\' && !escaped);
            }
        }
        return input.substring(start - 1);
    }
    
    @Override
    public String toString() {
        return this.lexeme + " @" + this.offset;
    }
}
```

## RaiseErrorToken

`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\RaiseErrorToken.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import org.apache.commons.lang3.StringUtils;
import org.jitterbit.util.text.partition.Token;
import org.jitterbit.util.text.partition.OneOfToken;

final class RaiseErrorToken extends OneOfToken implements Token
{
    public RaiseErrorToken() {
        super(new String[] { "RaiseError(" }, false);
    }
    
    public String lexeme() {
        return StringUtils.removeEnd(super.lexeme(), "(");
    }
}
```

## FunctionToken

`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\FunctionToken.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import java.util.stream.Stream;
import org.jitterbit.integration.data.script.FunctionCategory;
import org.jitterbit.integration.data.script.Function;
import java.util.stream.Collector;
import java.util.stream.Collectors;
import java.util.List;
import org.jitterbit.integration.data.script.FunctionRegistry;
import org.apache.commons.lang3.StringUtils;
import org.jitterbit.util.text.partition.Token;
import org.jitterbit.util.text.partition.OneOfToken;

final class FunctionToken extends OneOfToken implements Token
{
    private static final String[] TOKENS_JB;
    private static final String[] TOKENS_JS;
    
    public FunctionToken(final boolean isJavaScript) {
        super(isJavaScript ? FunctionToken.TOKENS_JS : FunctionToken.TOKENS_JB, false);
    }
    
    public String lexeme() {
        return StringUtils.removeEnd(super.lexeme(), "(");
    }
    
    private static String[] createTokens(final boolean isJavaScript) {
        final FunctionRegistry functions = FunctionRegistry.getRegistry(isJavaScript);
        final List<String> tokens = functions.getCategories().stream().flatMap(c -> c.getFunctions().stream()).map(f -> f.getName() + (isJavaScript ? "" : "(")).collect((Collector<? super Object, ?, List<String>>)Collectors.toList());
        return tokens.toArray(new String[tokens.size()]);
    }
    
    static {
        TOKENS_JB = createTokens(false);
        TOKENS_JS = createTokens(true);
    }
}
```

## OperatorToken

`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\OperatorToken.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import org.jitterbit.util.text.partition.Token;
import org.jitterbit.util.text.partition.OneOfToken;

final class OperatorToken extends OneOfToken implements Token
{
    private static final String[] TOKENS;
    
    public OperatorToken() {
        super(OperatorToken.TOKENS, true);
    }
    
    static {
        TOKENS = new String[] { "<=", ">=", "==", "!=", ">", "<", "&", "|", "^", "+", "-", "*", "/", ";" };
    }
}
```

## BooleanConstant

`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\BooleanConstant.java`

```java
package org.jitterbit.util.text.partition;

public class BooleanConstant extends OneOfToken implements Token
{
    public BooleanConstant() {
        super(new String[] { "true", "false" }, false, true);
    }
}
```

## GroupingToken

`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\GroupingToken.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import org.jitterbit.util.text.partition.Token;
import org.jitterbit.util.text.partition.OneOfToken;

final class GroupingToken extends OneOfToken implements Token
{
    public GroupingToken() {
        super(new String[] { "(", ")" }, true);
    }
}
```

## SourcePathToken

`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\SourcePathToken.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import org.jitterbit.integration.structure.mapping.PathSeparator;
import org.jitterbit.util.text.partition.Token;

final class SourcePathToken implements Token
{
    private String lexeme;
    private int offset;
    
    public String lexeme() {
        return this.lexeme;
    }
    
    public boolean isWhitespace() {
        return false;
    }
    
    public boolean matches(final String input, final int offset) {
        if (Character.isJavaIdentifierStart(input.charAt(offset))) {
            final int end = this.getEndPosition(input, offset + 1);
            this.lexeme = input.substring(offset, end);
            this.offset = offset;
            return true;
        }
        this.lexeme = null;
        this.offset = -1;
        return false;
    }
    
    public int offset() {
        return this.offset;
    }
    
    private int getEndPosition(final String input, final int start) {
        for (int n = start, len = input.length(); n < len; ++n) {
            final char c = input.charAt(n);
            if (!Character.isJavaIdentifierPart(c) && !PathSeparator.isSeparator(c)) {
                return n;
            }
        }
        return input.length();
    }
    
    @Override
    public String toString() {
        return this.lexeme + " @" + this.offset;
    }
}
```

## GlobalDataElementToken

`jitterbit-studio-core-ui-1.0.0-SNAPSHOT\org\jitterbit\integration\client\ui\script\partition\GlobalDataElementToken.java`

```java
package org.jitterbit.integration.client.ui.script.partition;

import org.jitterbit.integration.dataelement.DeSyntax;
import org.jitterbit.util.text.partition.Token;

public final class GlobalDataElementToken implements Token
{
    private String lexeme;
    private int offset;
    
    public GlobalDataElementToken() {
        this.offset = -1;
    }
    
    public boolean isWhitespace() {
        return false;
    }
    
    public String lexeme() {
        return this.lexeme;
    }
    
    public boolean matches(final String input, final int offset) {
        if (DeSyntax.SCRIPT.isStartMarker(input.charAt(offset))) {
            final int end = this.getEndOffset(input, offset);
            if (end - offset > 1) {
                this.offset = offset;
                this.lexeme = input.substring(offset, end);
                return true;
            }
        }
        this.offset = -1;
        this.lexeme = null;
        return false;
    }
    
    public int offset() {
        return this.offset;
    }
    
    private int getEndOffset(final String input, final int start) {
        int index = start + 1;
        for (int len = input.length(); index < len; ++index) {
            final char c = input.charAt(index);
            if (!isValid(c)) {
                break;
            }
        }
        return index;
    }
    
    private static boolean isValid(final char c) {
        switch (c) {
            case '!':
            case '\"':
            case '&':
            case '\'':
            case '(':
            case ')':
            case '*':
            case '+':
            case ',':
            case '-':
            case '/':
            case ';':
            case '<':
            case '=':
            case '>':
            case '[':
            case ']':
            case '^':
            case '{':
            case '|':
            case '}': {
                return false;
            }
            default: {
                return !Character.isWhitespace(c);
            }
        }
    }
    
    @Override
    public String toString() {
        return this.lexeme + " @" + this.offset;
    }
}
```

## RegExToken

`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\RegExToken.java`

```java
package org.jitterbit.util.text.partition;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class RegExToken implements Token
{
    private final Pattern pattern;
    private Matcher matcher;
    private String lexeme;
    private int offset;
    
    public RegExToken(final String pattern) {
        this.pattern = Pattern.compile(pattern);
        this.offset = -1;
    }
    
    @Override
    public String lexeme() {
        return this.lexeme;
    }
    
    @Override
    public boolean isWhitespace() {
        return false;
    }
    
    @Override
    public boolean matches(final String input, final int offset) {
        final String part = input.substring(offset, input.length());
        this.matcher = this.pattern.matcher(part);
        if (this.matcher.find() && this.matcher.start() == 0) {
            this.offset = offset;
            this.lexeme = part.substring(0, this.matcher.end());
            return true;
        }
        this.offset = -1;
        this.lexeme = null;
        return false;
    }
    
    @Override
    public int offset() {
        return this.offset;
    }
    
    @Override
    public String toString() {
        return this.lexeme + " @" + this.offset;
    }
}
```

## WordToken

`jitterbit-utils-1.0.0-SNAPSHOT\org\jitterbit\util\text\partition\WordToken.java`

```java
package org.jitterbit.util.text.partition;

import java.text.BreakIterator;

public class WordToken implements Token
{
    private String lexeme;
    private int offset;
    
    @Override
    public String lexeme() {
        return this.lexeme;
    }
    
    @Override
    public int offset() {
        return this.offset;
    }
    
    @Override
    public boolean isWhitespace() {
        return false;
    }
    
    @Override
    public boolean matches(final String input, final int offset) {
        final BreakIterator it = BreakIterator.getWordInstance();
        final String part = input.substring(offset, input.length());
        it.setText(part);
        final int start = it.first();
        final int end = it.next();
        if (end == -1) {
            this.offset = -1;
            this.lexeme = null;
            return false;
        }
        this.offset = offset;
        this.lexeme = part.substring(start, end);
        return true;
    }
    
    @Override
    public String toString() {
        return this.lexeme + " @" + this.offset;
    }
}
```