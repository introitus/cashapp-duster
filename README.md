# cashapp-duster
getmoney

> webhook-redo@1.0.0 test
> node test.js

Verified webhook received: { amount: 19.99, currency: 'USD', status: 'success' }
PASS: Accept valid signed payload
PASS: Reject missing signature
PASS: Reject invalid signature
PASS: Reject malformed signature
PASS: Reject malformed JSON
PASS: Reject invalid amount
PASS: Reject invalid currency
PASS: Reject unknown transaction status
PASS: Reject JSON array payload
PASS: Reject unsupported content type

Results: 10/10 passed

┌──(blackmanatee㉿xxxglaciarmexicanodeMontanaxxx)-[~/cashapp-assignment]
└─$ function readJsonBody(req) {
  return new Promise((resolve, reject) => {
    const contentType = String(req.headers['content-type'] || '')
      .split(';', 1)[0]
      .trim()
      .toLowerCase();

    if (contentType !== 'application/json') {
      const err = new Error('Content-Type must be application/json');
      err.statusCode = 415;
      err.code = 'unsupported_media_type';
      return reject(err);
    }

    let bytes = 0;
    const chunks = [];
    let settled = false;

    const fail = (statusCode, code, message) => {
      if (settled) return;
      settled = true;

      const err = new Error(message);
      err.statusCode = statusCode;
      err.code = code;
      reject(err);
    };

    req.on('data', (chunk) => {
} }););esolve(parsed);0, 'invalid_json_type', 'JSON body must be an object');e error.
-bash: syntax error near unexpected token `{'
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `';','
-bash: syntax error near unexpected token `.toLowerCase'
-bash: syntax error near unexpected token `{'
-bash: syntax error near unexpected token `('
err.statusCode: command not found
err.code: command not found
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `}'
-bash: let: =: syntax error: operand expected (error token is "=")
Command 'const' not found, did you mean:
  command 'coinst' from deb coinst
Try: sudo apt install <deb name>
-bash: let: =: syntax error: operand expected (error token is "=")
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `return'
Command 'settled' not found, did you mean:
  command 'settle' from deb settle
Try: sudo apt install <deb name>
-bash: syntax error near unexpected token `('
err.statusCode: command not found
err.code: command not found
-bash: syntax error near unexpected token `err'
-bash: syntax error near unexpected token `}'
-bash: syntax error near unexpected token `'data','
-bash: syntax error near unexpected token `return'
bytes: command not found
-bash: syntax error near unexpected token `{'
-bash: syntax error near unexpected token `413,'
-bash: syntax error near unexpected token `;'
-bash: return: can only `return' from a function or sourced script
-bash: syntax error near unexpected token `}'
-bash: syntax error near unexpected token `chunk'
-bash: syntax error near unexpected token `}'
-bash: syntax error near unexpected token `'aborted','
-bash: syntax error near unexpected token `400,'
-bash: syntax error near unexpected token `}'
-bash: syntax error near unexpected token `'error','
-bash: syntax error near unexpected token `400,'
-bash: syntax error near unexpected token `}'
-bash: syntax error near unexpected token `'end','
-bash: syntax error near unexpected token `return'
-bash: syntax error near unexpected token `('
-bash: !raw: event not found
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `}'
Command 'try' not found, did you mean:
  command 'dry' from snap dry (v0.12.2+git10.af846a8e)
  command 'trs' from deb konwert
  command 'trx' from deb python3-trx-python
  command 'tty' from deb coreutils
  command 'pry' from deb pry
  command 'tr' from deb coreutils
  command 'tre' from deb tre-command
  command 'trf' from deb trf
See 'snap info <snapname>' for additional versions.
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `}'
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `}'
-bash: !isPlainObject: event not found
-bash: syntax error near unexpected token `('
-bash: syntax error near unexpected token `}'
Command 'settled' not found, did you mean:
  command 'settle' from deb settle
Try: sudo apt install <deb name>
-bash: syntax error near unexpected token `parsed'
-bash: syntax error near unexpected token `}'
-bash: syntax error near unexpected token `}'
-bash: syntax error near unexpected token `}'

┌──(blackmanatee㉿xxxglaciarmexicanodeMontanaxxx)-[~/cashapp-assignment]
└─$
