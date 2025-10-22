# SocketManagerComponent

## 📘 개요 (Overview)

- 이 액터 컴포넌트는 Owner의 MeshComponent의 특정 소켓에 다양한 오브젝트(Static Mesh, Skeletal Mesh, Actor 등)를 동적으로 부착(Attach) 하는 역할을 합니다.
- 주로 장비(Equipment), 장식(Accessory), 또는 모듈형 캐릭터(Modular Character) 등의 시각적 요소를 관리하는 데 사용됩니다.

## 🧩 종속성 (Dependencies)

- 부모 클래스 (Parent Class): `ActorComponent`
- 모듈 종속성 (Module Dependencies): `DataManager`
- 인터페이스 종속성 (Interface Dependencies): `SocketDataInterface`

## ⚙️ 주요 변수 (Properties)

변수명 | 설명
-- | --
SlotConfigs | 소켓 설정 정보를 담고 있는 배열
DataAssetType | 에셋 매니저에서 스캔할 데이터 에셋 타입명

## 🧩 주요 메서드 (Methods)

메서드명 | 설명
-- | --
SetRootMesh | 기준이 되는 루트 메시 컴포넌트를 설정
ResetSocket | 특정 소켓을 기본값으로 설정
SetSocketByStaticMesh | Static Mesh를 소켓에 부착
SetSocketBySkeletalMesh | Skeletal Mesh를 소켓에 부착
SetSocketByActorClass | Actor 스폰 후 소켓에 부착
SetSocketByData | DataAsset을 기반으로 소켓에 오브젝트 부착
SetSocketByID | DataAsset ID를 기반으로 소켓에 오브젝트 부착
SetMaterial | 소켓에 부착된 오브젝트의 머티리얼 변경
SetMaterialByName | 머티리얼 슬롯 이름을 통해 소켓에 부착된 오브젝트의 머티리얼 변경

## 🎬 사용 예시 (Usage Example)
```cpp
void UEquipmentManagerComponent::OnEquip(const FEquipmentSlot& Slot)
{
    if (SocketManager.IsValid())
    {
        auto SocketTag = Slot.SocketTag;

        auto Data = Slot.Equipment->GetDefinition();
        auto SocketName = IEquipmentDataInterface::Execute_GetSocketName(Data);
        auto SocketTagsToHide = IEquipmentDataInterface::Execute_GetSocketTagsToHide(Data);
        auto StaticMesh = IEquipmentDataInterface::Execute_GetStaticMesh(Data);
        auto SkeletalMesh = IEquipmentDataInterface::Execute_GetSkeletalMesh(Data);
        auto ActorClass = IEquipmentDataInterface::Execute_GetActorClass(Data);

        if (!ActorClass.IsNull())
        {
            SocketManager->SetSocketByActorClass(ActorClass.LoadSynchronous(), SocketTag, SocketName, SocketTagsToHide);
        }
        else if (!SkeletalMesh.IsNull())
        {
            SocketManager->SetSocketBySkeletalMesh(SkeletalMesh.LoadSynchronous(), SocketTag, SocketName, SocketTagsToHide);
        }
        else if (!StaticMesh.IsNull())
        {
            SocketManager->SetSocketByStaticMesh(StaticMesh.LoadSynchronous(), SocketTag, SocketName, SocketTagsToHide);
        }
    }
}

void UEquipmentManagerComponent::OnUnEquip(const FEquipmentSlot& Slot)
{
    if (SocketManager.IsValid())
    {
        SocketManager->ResetSocket(Slot.SocketTag);
    }
}
```
