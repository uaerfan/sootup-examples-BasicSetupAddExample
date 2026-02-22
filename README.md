For simple add function implementation in soot-up.
Expected Output:

=== Jimple for: <demo.TargetProgramAddExample: int add(int,int)> ===
{
    int a, b;
    unknown $stack2;


    a := @parameter0: int;
    b := @parameter1: int;
    $stack2 = a + b;

    return $stack2;
}


Print Local Variables:
a
b
$stack2

Stmp Graph:
a := @parameter0: int
b := @parameter1: int
$stack2 = a + b
return $stack2

=== CFG Nodes (Statements) ===
  a := @parameter0: int
  b := @parameter1: int
  $stack2 = a + b
  return $stack2

=== CFG Edges (Stmt -> Successors) ===
  a := @parameter0: int  -->  b := @parameter1: int
  b := @parameter1: int  -->  $stack2 = a + b
  $stack2 = a + b  -->  return $stack2
  return $stack2  -->  [EXIT]
