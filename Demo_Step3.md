# Transformation Rules Behind POLCA

POLCA’s key strength consists in the ability to transform dataflow graphs by exploiting the mathematical nature of the application: mathematical formulas can be expressed and evaluated in different ways which impacts on the algorithm and hence the data flow. A typical example can be found in map-reduce steps, though POLCA allows for more complex transformations too. In the following we illustrate how POLCA transforms the n-Body code of this example:

## Analysis

Given the annotated code:

```
void bodyForce(Triple *pos,Triple *vel, float dt, int n) {
  #pragma polca func zipWith UpdV pos vel vel;
  for (int i = 0; i < n; i++) 
    #pragma polca def UpdV;
    #pragma polca input pos[i] vel[i];
    #pragma polca output vel[i]; {
    float Fx = 0.0f;
    float Fy = 0.0f;
    float Fz = 0.0f;
    
    #pragma polca func foldl IncrF (Fx,Fy,Fz) pos (Fx,Fy,Fz);
    for (int j = 0; j < n; j++) 
      #pragma polca def IncrF;
      #pragma polca input (Fx,Fy,Fz) pos[j];
      #pragma polca output (Fx,Fy,Fz); {
      float dx = pos[j].x - pos[i].x;
      float dy = pos[j].y - pos[i].y;
      float dz = pos[j].z - pos[i].z;
      float distSqr = dx*dx + dy*dy + dz*dz + SOFTENING;
      float invDist = 1.0f / sqrtf(distSqr);
      float invDist3 = invDist * invDist * invDist;

      Fx = Fx + invDist3*dx;
      Fy = Fy + invDist3*dy;
      Fz = Fz + invDist3*dz; }

    vel[i].x = vel[i].x + dt*Fx;
    vel[i].y = vel[i].y + dt*Fy;
    vel[i].z = vel[i].z + dt*Fz; } }

void integrate(Triple *pos,Triple *vel, float dt, int n) {
  #pragma polca func zipWith UpdP pos vel pos;
  for (int i = 0 ; i < n; i++) 
    #pragma polca def UpdP;
    #pragma polca input pos[i] vel[i];
    #pragma polca output pos[i]; {
    pos[i].x = pos[i].x + vel[i].x*dt;
    pos[i].y = pos[i].y + vel[i].y*dt;
    pos[i].z = pos[i].z + vel[i].z*dt; } }

int main(const int argc, const char** argv) {
  for (int iter = 1; iter <= nIters; iter++) {
    bodyForce(pStruct,vStruct,dt,nBodies);
    integrate(pStruct,vStruct,dt,nBodies); } }
```

We can identify the following main repetition structures:

<img src="https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/mathtransformation.png" width="300">

The parser will transform this code into

```
bodyForce = n(pos,vel) -->
  let
    vel'9 = zipWith
      (\p_4 -->
        (\v_5 -->
          let
            fx = 0
            fy = 0
            fz = 0
            (fx'3,fy'4,fz'5) = foldl
              (\(f_0,f_1,f_2) -->
                \p_3 -->
                  let
                    dx = x p_3 - x p_4
                    dy = y p_3 - y p_4
                    dz = z p_3 - z p_4
                    distSqr = dx * dx + dy * dy + dz * dz + SOFTENING
                    invDist = 1 / sqrt distSqr
                    invDist3 = invDist * invDist * invDist
                    f_0'0 = f_0 + dx * invDist3
                    f_1'1 = f_1 + dy * invDist3
                    f_2'2 = f_2 + dz * invDist3
                  in
                    (f_0'0,f_1'1,f_2'2))
              (fx,fy,fz)
              pos
            v_5'6 = v_5 { x = x v_5 + dt * fx'3 }
            v_5'7 = v_5'6 { y = y_v 5'6 + dt * fy'4 }
            v_5'8 = v_5'7 { z = z_v 5'7 + dt * fz'5 }
          in
            v_5'8)
      pos
      vel
  in
    vel'9

integrate = \(pos,vel) -->
  let
    pos'3 = zipWith
      (\p 0 -->
        \v 1 -->
          let
            p_0'0 = p_0 { x = x p_0 + x v_1 * dt }
            p_0'1 = p_0'0 { y = y p_0'0 + y v_1 * dt }
            p_0'2 = p_0'1 { z = z p_0'1 + z v_1 * dt }
          in
            p_0'2)
      pos
      vel
  in
    pos'3
```

This simplifies to

```
nBody (pos,vel) =
  let
    incrF p f q = let
        d = q - p
        distSqr = d ° d + SOFTENING
        invDist = 1 / sqrt distSqr
        invDist3 = invDist * invDist * invDist
      in
        f + invDist3 . d
    calcF pos p = foldl (incrF p) (0,0,0) pos
    updV f v = v + dt . f
    updP v p = p + dt . v
    timeStep (pos,vel) = let
        frc = map (calcF pos) pos
        vel' = zipWith updV frc vel
        pos' = zipWith updP vel' pos
      in
        (pos',vel')
  in
    timeStep (pos,vel)
```

## Transformation

The main basis of the code can be formulated as

```
frc = map (calcF pos) pos
vel' = zipWith updV frc vel
pos' = zipWith updP vel' pos
```

which can be depicted as

![](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/math_nbody1.png)

This consists in 3 major steps which can be fused mathematically into

```
pos' = zipWith updP
  (zipWith updV
    (map (calcF pos) pos)
    vel)
  pos
```

![](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/math_nbody2.png)

And in turn then segmented according to a workload ratio as

```
pos' = zipWith (map H |> zipWith G) xss yss
```

![](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/math_nbody3.png)

which translates into a transformation of the kind

```
for (i ... < nPar ...) {
  for (j ... < n ...) {
    ... bodyForce ...
  }
  for (j ... < n ...) {
    ... velocities ... 
  }
  for (j ... < n ...) {
    ... integrate ... 
  }
}
```
