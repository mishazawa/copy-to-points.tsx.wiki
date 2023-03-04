```tsx
import { useFrame } from '@react-three/fiber';
import { MutableRefObject, useEffect } from 'react';
import { Object3D, Matrix4 } from 'three';

export function useSolution(obj: MutableRefObject<Object3D>, target: MutableRefObject<Object3D>) {
  const tempMat = new Matrix4();
  const originalMat = new Matrix4();

  useEffect(() => {
    obj.current.updateMatrixWorld();
    originalMat.copy(obj.current.matrixWorld);
  }, []);

  useFrame(() => {
    tempMat.identity();
    tempMat.multiplyMatrices(target.current.matrixWorld, originalMat);
    tempMat.decompose(obj.current.position, obj.current.quaternion, obj.current.scale);
  });
}

```